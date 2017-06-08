# Organization

This tutorial only works with [revision 29](https://github.com/diana-hep/shredtypes/releases/tag/rev29). See the end of this document for updates starting at revision 33.

**Update:** I've decided to give up on recursively defined types. Getting the iterators right involves too much copying of indexes (to unwind-protect). The use-case, trees, can be implemented using pointers, once I add pointers. Without recursively defined types, there's no advantage to "recursive counters" over "Arrow style" (see paper), so I'm going to focus on "Arrow style" only.

```
├── README.md
└── shredtypes             someday a PyPI package
    ├── typesystem         module for defining type systems in layers
    │   ├── defs.py        base classes and common functions
    │   ├── lr.py          LR for the list-record layer; will eventually become
    |   |                      an "LRUP" layer for list-record-union-pointer
    │   ├── np.py*         primitive types layer from Numpy dtypes
    │   └── fromdata.py    functions for inferring a type from given Python data
    ├── flat               module for handling flat arrays
    │   ├── defs.py        base classes and common functions
    │   ├── names.py       managing names in the flat array namespace
    │   └── np.py*         Numpy as the flat arrays
    └── shred.py           turning objects into flat arrays and back again

*Numpy dependencies are isolated within these two submodules.
(Dtypes are used elsewhere, but only in a duck-typed way.)
```

# Defining types

Start by importing the Numpy primitive layer (`typesystem.np`) and the LR layer (`typesystem.lr`).

```
from shredtypes.typesystem.np import *
from shredtypes.typesystem.lr import *
```

## Primitive types

Primitives from `typesystem.np` have the same names as Numpy dtypes:
   * `uint8` 8-bit unsigned
   * `int32` 32-bit integer
   * `float64` IEEE double
   * `complex128` complex because Numpy has this feature, so we inherit it.

## Nullable types

These types are not by default nullable, but just do
```
nullable(float64)
```
to convert a non-nullable type into a nullable one.

Null values are represented using special values, stealing from the dynamic range of the type (as opposed to using bitmasks or Parquet-style definition levels).
   * Floating point types use IEEE `NaN` as null (so there is no distinction between `NaN` and null).
   * Signed integer types use the minimum value of their range (`-2**(n-1)` for `n` bits), which has the same bit pattern as the same-width floating point number and symmetrizes the range (`+- (2**(8-1) - 1)`).
   * Unsigned integer types use the maximum value of their range (`2**n - 1`).
   * Complex types use floating point `NaN` for both real and imaginary parts; `NaN` for only one of the two parts is undefined.

In principle, a large number of nulls should compress down as well as bitmasks and definition levels.

## Lists

Lists are homogeneous, parameterized by one type:

```
List(int32)
List(List(int32))
List(List(List(int32)))
List(List(List(List(int32))))
```

and lists are nullable (though I might change that: we might not care about the difference between a missing list and an empty list).

## Records

Records have named, typed fields but no names. Therefore, any type checks based on these records are structural (do you have the right field names and types?) rather than nominal (do you have the right name, assuming a global namespace of record names). This is more flexible, and you can always derive names from the structure if you need to shoehorn these types into a nominally typed language.

The fields can be provided as a dictionary.

```
Record({"x": int32, "y": float64})
Record(dict(x = int32, y = float64))
```

Records and lists can be mixed and matched in any way.

```
List(Record({"x": int32, "y": List(Record({"z": List(float64)}))}))
```

Records _cannot_ be nullable, which is a consequence of using special values in primitives and the fact that records get "compiled away" when converted into arrays. You can make all fields of a record nullable, but a single bitmask for the whole record might compress better than that. 

## Recursively defined types

All types take a "label" and can refer to themselves using this label. That makes it possible to define types recursively, and an additional function "resolves" those labels to create circular connections in the type object.

This is a tree:
```
resolve(Record({"children": List("T"), "data": float64}, label="T"))
```

The resolve function can also take a list of separately rooted types to resolve them together. For example,
```
x, y = resolve(List("X", label="Y"), List("Y", label="X"))
```
assigns the following (note that the repr shows you just enough to understand each type in isolation).
   * `x → List(List('Y', label='X'), label='Y')`
   * `y → List(List('X', label='Y'), label='X')`

Only lists and (someday) unions can make a recursive type that can have finite (expressible) data. Only records can make recursive types have content other than their structure. Pure-structure recursive types like
```
resolve(List("L", label="L"))
```
won't be supported. (I'm not interested in doing Peano arithmetic on `[[], [[], [[]]], [[], [], [[]]]]`.)

## Runtime types

The primitive layer defines all the fixed-width numbers and the LRUP layer defines lists, records, (someday) unions, and (someday) pointers. This is a complete set of data storage types, but the set of runtime types is open-ended, new ones will always be devised. However, all runtime types of interest can be losslessly expressed as storage types. For example,
   * MAC addresses are `List(uint8)` where each list happens to have length 6. It will be accompanied by a list-size array full of sixes, but who cares? That compresses to almost nothing.
   * Unicode strings are `List(uint8)` with variable width. 1, 2, 3, or 4 `uint8` values are interpreted as Unicode characters.
   * Same for arbitrary-precision integers and ratios.
   * Lookup tables are stored as `List(Record({"key": K, "value": V}))` but should be decerialized into hashmaps. We need an iterator over the list of records and a high-level interface that fills the hashmap form before giving it to the user.

For applications like these, one would make a subclass of `Type` (the base type of `Primitive`, `List`, and `Record`) and `Type.register("name", cls)` it in a global registry. This name gets associated with the runtime type when it is saved and reading it back will invoke methods on the subclass `cls`, which can do anything. That way, a `List(uint8)` of MAC addresses gets interpreted differently from a `List(uint8)` of Unicode strings. Note that this is adding a nominative layer on top of our structural type system.

Runtime types have not been implemented, but I've set the groundwork in place to allow for them.

# Shredding and unshredding data

Functions are in place to shred and unshred data, though these will eventually be wrapped up in a less labor-intensive interface. This section acts as a walkthrough of the process.

```
from shredtypes.shred import *
```

## Step 1: define a type

Either use the type constructors above or `shredtypes.typesystem.fromdata.infertype` to infer a type from some data. Let's use the following example:
```
tpe = resolve(List(List(Record({"a": int32, "b": float64}))))
```
(The `resolve` isn't necessary, but an automated tool would always apply it. This is the example from my talk and whitepaper.)

## Step 2: declare the array names and types

A single data structure may be shredded into many arrays. These will go into a namespace of arrays, like a dictionary of Python arrays or URLs of binary blobs on a webserver, and we don't want to clobber other names in the namespace. Therefore, all generated names are suffixed onto a `"basename"`, so the user only needs to ensure that the basename is a unique prefix. For instance, the full path of an empty directory in S3.

```
dtypes = declare(tpe, "basename")
```

This does two things: (1) gives you a dictionary of array names to dtypes and (2) connects the elements of `tpe` to their corresponding array names (changes it in-place).

   * `dtypes` becomes

         {'basename[][]@size': dtype('uint64'),
          'basename[][]-a': dtype('int32'),
          'basename[][]-b': dtype('float64')}`

   * `tpe.items.items.fields["a"].arrayname`, for instance, becomes

         'basename[][]-a'

## Step 3: create appendable arrays

For now, we'll use Python lists. They're easy to inspect. This is no longer possible in Revision 33 (see below).
```
arrays = {n: [] for n, d in dtypes.items()}
```

## Step 4: insert a few values

```
obj = [[{"a": 1, "b": 1.1}], [], [{"a": 2, "b": 2.2}, {"a": 3, "b": 3.3}]]
toflat(obj, tpe, arrays, "basename")
```

The `toflat` function shreds a data structure and fills up the arrays (in-place, using `append`). Now the `arrays` should look like this:
```
{'basename[][]@size': [3, 1, 0, 2],
 'basename[][]-a': [1, 2, 3],
 'basename[][]-b': [1.1, 2.2, 3.3]}
```

## Step 5: read them back

Define some indexes and call `fromflat`:
```
indexes = {n: 0 for n in dtypes}
out = fromflat(arrays, indexes, tpe, "basename")
```
which returns the original data.
```
out → [[{'a': 1, 'b': 1.1}], [], [{'a': 2, 'b': 2.2}, {'a': 3, 'b': 3.3}]]
obj == out
```

## Writing data to files

The `NumpyFillable` objects can be bound in a `NumpyFillableGroup`, which has `write` and `reset` methods. In a big filling job, you fill the arrays until you run low on memory, then `write`, then `reset`, then continue filling.

Naturally, these Numpy-based functions are concrete subclasses of more general interfaces.

## Reading from files

Notice that `NumpyStream` reads from a Numpy zip file in a continuous way.

## Recursive data types

I've tested a few variations on tree structures, and it works. Interestingly, the shredding/unshredding algorithms _didn't have to be modified_ to support recursive data types.

## Extracting data types from names

In a good system, there should be a way to save the type schemas as JSON (or something) and save them near or associated with the data. However, if that isn't possible, the type schemas are stored losslessly in the generated names of the arrays in the namespace. Thus, both the data and the types get shredded: the data are encoded in flat arrays and the types are encoded in string names.

This is why the name handling is complex enough to require its own module. It has to store labels and runtime names with proper handling of recursive types (which can generate ambiguous names).

## FAST shredding/unshredding

The implementations you see here are slow and simple, doing type checks in the hot loop, making it slower than it needs to be. My next step is to generate Python code from the type objects (with attached array names). Most of the checks can be taken out of the loop, leaving just index incrementation and array dereferencing. Next after that is to try to lower them into Numba code.

## API changes

Starting at Revision 33, you can no longer use plain Python lists and dictionaries as `arrays`, but some Numpy-based classes adhering to generic interfaces:

```
from shredtypes.flat.np import *
arrays = arrays = NumpyFillableGroup(dtypes)
```

This `NumpyFillableGroup` uses Numpy arrays as fillable buffers, allocating in 1 MB blocks. All of these satisfy interfaces that aren't Numpy-specific.

Now the full procedure (for a recursive type) is:

```
>>> tpe = resolve(List(Record(dict(children=List("T"), data=float64), label="T")))

>>> dtypes = declare(tpe, "x")

>>> arrays = NumpyFillableGroup(dtypes)

>>> toflat([{"children": [{"children": [{"children": [], "data": 3.3}],
             "data": 2.2}, {"children": [], "data": 4.4}], "data": 1.1},
             {"children": [], "data": 5.5}], tpe, arrays, "x")

>>> arrays.byname("x[T]%T-children[T]@size")._arrays
[array([2, 2, 1, ..., 0, 0, 0], dtype=uint64)]

>>> fromflat(arrays, tpe, "x")
[{'data': 1.1000000000000001, 'children': [{'data': 2.2000000000000002,
 'children': [{'data': 3.2999999999999998, 'children': []}]}, {'data':
4.4000000000000004, 'children': []}]}, {'data': 5.5, 'children': []}]
```
(which is the same as what went in).