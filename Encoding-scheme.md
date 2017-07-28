## About this document

This document describes how **PLUR** encodes **Primitives**, **Lists**, **Unions**, and **Records** as flat arrays, including the naming convention that preserves type information. It is described in a language-independent way, serving as a specification for implementing PLUR in other languages.

# Description of PLUR types

## Fundamental generators

Data types are constructed from instances of the following four generators:

### Primitive

Primitives are parameterized by bit width and interpretation, usually numerical types like "int32" or "float64". These are inherited from the underlying array system— different implementations may have different sets of available primitive types. However, all primitives must have a fixed bit width, so "string" is not a permissible primitive type. Even "UTF-8 character" is not allowed, since UTF-8 characters are variable width sequences. Valid types include "UTF-32 character" and "ASCII character".

Numpy provides `bool` (8-bit logical), `int8`, `uint8`, `int16`, `uint16`, `int32`, `uint32`, `int64`, `uint64` (signed and unsigned integers of various bit widths), `float32`, `float64`, `float128` (floating point types of various bit widths), `complex64`, `complex128`, `complex256` (complex floating point types; real number first). It does not include a 1-bit logical type, though such a type could be useful.

One primitive type is a subtype of another if the former represents a subset of the latter. This relies on an interpretation of the bit patterns as values. Thus, `int8` is a subtype of `int16` (because all `int8` values can be found in `int16`) but not `uint8` (because `int8` contains negative numbers and `uint8` does not). All integer values are considered subtypes of floating point values, even though some very large `int64` values don't have an exact match within `float64`, they're approximated by the `float64` value `inf`.

Boolean values (`false` and `true`) are not considered a subtype of integers: `false` is not equivalent to `0`. In a system with character types, numbers are not subtypes of characters or vice-versa, regardless of bit width.

### List

Lists are parameterized by their contained type, such as `List(X)`. Lists are:

   * **Homogeneous:** all contents of a list are identically typed.
   * **Covariant:** if `X` is a subtype of `Y`, `List(X)` is a subtype of `List(Y)`.
   * **Arbitrary-length:** the length of a list is not specified by its type.

Lists can contain any type, including other lists. Types in PLUR cannot be recursively defined, so the maximum possible depth of List values is determined by their type.

List values intrinsically have an order, but this order does not need to be meaningful to the functions that accept them. In other words, a "set" type could be encoded as a List.

### Union

Values of Union type may be one of several pre-specified types. A Union type is parameterized by these possibilities as `Union(X, Y, Z, ...)`, with the following constraints:

   * No meaning is associated with the order of types given by the user and duplicates are eliminated: they are a set. However, a PLUR implementation must define a stable sort on types to lay them out as arrays in a deterministic order.
   * There must be at least two possible types (after duplicate elimination), since a `Union(X)` may as well be `X` (and `Union()` doesn't mean anything).
   * None of the possible types may themselves be Unions, though an implementation could flatten the user's input. For example, if a user writes `Union(Union(X, Y), Z)`, an implementation could interpret that as `Union(X, Y, Z)`.
   * The set of possibilities may contain subtype-supertype relationships. For example, `Union(int32, float64)` is valid even though any value that is an `int32` is also a `float64`. That way, the values that _can be_ represented as integers _are_ represented as integers. This is even more important for subtype-supertype relationships among records: `Union(Record(x=int32, y=float64), Record(x=int32))` saves both fields for objects that have them and only one field for objects that don't.

Unlike the C language, PLUR Unions are tagged, meaning that there's a runtime value specifying which type a particular object belongs to. Furthermore, a PLUR implementation must unambiguously assign values to one of its possible types: always preferring subtypes over supertypes but generally from more specific types to less specific types.

That is, a value of `3` could be an `int32` or a `float64`, but it must be tagged as `int32` because this is the subtype. A value of `{"x": 5, "y": 2.2}` could be a `Record(x=int32, y=float64)` or a `Record(x=int32)`, but it must be tagged as `Record(x=int32, y=float64)` because this is the subtype. For a less clear-cut example, neither `uint8` (from 0 to 255, inclusive) nor `int8` (from -128 to 127, inclusive) is a subset of the other. A value of `10` satisfies both. A PLUR implementation must have a deterministic algorithm for deciding how to tag this value. (The reference implementation chooses unsigned over signed.)

Union subtypes follow the same rule as the other generators: if the set of values that can be represented by one type is contained within the set of values represented by another, the former is a subtype of the latter. Unlike other generators, both do not have to be Unions: `Union(uint8, int8)` is a subtype of `int16`.

### Record

Records are parameterized by an ordered list of contained types or a set of name-type pairs. Notably, the Records themselves are not named: two Record types are considered the same if they have the same contents.

The contained types may either be an ordered list (anonymous tuple) or a set of named types (struct/class), but not both. In the latter case, names must satisfy this regular expression: `[a-zA-Z_][a-zA-Z_0-9]*` (alphanumeric with underscores, not leading with a number). An anonymous tuple may be thought of as a record with positive integer field names, since all other aspects are identical.

A value is a member of a given Record type if it contains all the members (with the right types) required of the Record. This value may have additional members, not requested by the Record. That is, an object with floating point fields `x`, `y`, `z` is a member of type `Record(x=float64, y=float64, z=float64)`, but it is also a member of type `Record(x=float64, y=float64)`.

One Record is a subtype of another Record type if (a) both are tuples and the latter has a starting subsequence of the fields of the former or (b) both are named and the latter has a subset of the name-type pairs of the former. Thus, `Record(x=float64, y=float64, z=float64)` is a subtype of `Record(x=float64, y=float64)`. This agrees with our intuition: a "cat" Record is a subtype of an "mammal" Record if "mammal" has height, weight, and furriness attributes while "cat" has these attributes and also calico, breed, and whisker length.

## Runtime types

Although `List(uint8)` may be interpreted as a string, this fact is not suggested by its bare type constructor. All types may therefore be labeled with runtime names and arguments. These labels do not influence its encoding as arrays— a `List(uint8)` gets decomposed into arrays in the same way regardless of whether it is meant to be a string— but they provide information about which functions the objects may be dispatched to, the traditional role of data types.

The runtime name is either not present or it is a string, and the runtime arguments are an ordered sequence of strings (which may be empty). The set of possible runtime names is limited to those known to the runtime system, though they should be identifiers (regular expression `[a-zA-Z_][a-zA-Z_0-9]*`).

The implementation is free to interpret these strings in any way, though there are some common runtime types:

   * **Named(T)** labels any type as having name "T". This allows a runtime system to distinguish Record types like "Position" and "Velocity", which may have the same _x, y, z_ fields with a different interpretation: it may be illegal to pass such a Record into some functions, or maybe it would be dispatched to different, identically named functions. Similarly, two `float64` types may be labeled "Meters" and "Feet" to avoid unit conversion errors. Nominal type-checking is sometimes useful, and this provides a mechanism to opt in without complicating the data encoding.
   * **UTF8** labels a `List(uint8)` as variable-width Unicode, similarly for **UTF16**, **UTF16BE**, **UTF16LE**, **UTF32**, **UTF32BE**, and **UTF32LE**. An **ASCII** label is also an option, though it is contained in the UTF-8 case, because some runtime systems may not implement full Unicode semantics. For arbitrary-length byte arrays, use an unlabeled `List(uint8)` or name it with **Named(T)**.
   * **Optional** labels a `List(X)` as having no more than one element and instructs the runtime to interpret empty lists as "null" and singleton lists as the object they contain. This implements a "nullable type" or "maybe monad" for type-safe null checking.
   * **Pointer(N)** labels an integer type as a pointer into some other List "N". "N" must be the name of a List offset array (described below), possibly in a different PLUR data structure, but accessible to the runtime system. The integers are interpreted as indexes in that List, and "dereferencing" a pointer corresponds to accessing the element at that index.

Pointers have some important special cases. First, the typesystem described above does not allow for recursively defined types, such as a `Tree` Record that contains left and right `Optional(Tree)` members or a `List(Tree)` as children. This was deliberate, to minimize complexity. However, the same functionality and more is made possible by a `List(Graph)` where the `Graph` contains `Pointer(Graph)` children. The graph can even contain loops. Pointer dereferencing should be implemented with an explicit function (or `operator*` in C++) to avoid triggering infinite loops or dangling pointers without the user's help.

Another important application of pointers is to represent entries selected from a large `List`. In particle physics, this is known as an "event list," since the selection is usually from an enormous List of physics events. Selecting a subset of events is an important operation, and saving the result as a `List(Pointer("events-Lo"))`, rather than as a copy of all of the original dataset's attributes saves space and delays the decision about which attributes are worth saving. Furthermore, event lists may be produced by indexed databases, accelerating select/process jobs with a database operation followed by a sequential scan on its results.

Given their importance, pointers could have been elevated to the level of a fundamental generator ("PLURP"?), except that they are conveniently represented by primitive integers.

## JSON representation of types

Data types may have a JSON representation, and we describe it here as part of the language-agnostic specification to encourage interoperability.

   * Primitive types are represented by a string denoting their data type. (In the Numpy implementation, this is the string representation of the Numpy dtype.) They may also be represented as `{"primitive": X}` where `X` is this string, to allow for additional attributes (described below).
   * Lists are represented as `{"list": X}` where `X` is the contained type.
   * Unions are represented as `{"union": [X, Y, Z, ...]}` where `X, Y, Z...` are the possible types (in any order).
   * Records are represented as `{"record": {"namex": X, "namey": Y, ...}}` where `"namex"` etc. are the field names and `X` etc. are their types. If a Record is an anonymous tuple, the "names" are string representations of positive integers, starting with `"1"`.

JSON objects representing each type may additionally specify:

   * `"rtname": <string>` to label the type with a runtime name.
   * `"rtargs": [<strings>...]` to label the type with runtime arguments.
   * `"column": <string>` to override the default column association for this type.
   * Union types additionally have `"column2": <string>` because they require two columns (described below).
   * Any unrecognized key-value pairs are not an error.

# Representation of PLUR data

## Terminology

Now that data types and their values have been defined, we describe their translation into columns and arrays. We distinguish between columns and arrays as:

   * **column:** name and bit width/numeric interpretation (e.g. Numpy's dtype),
   * **array:** length and numerical data (always one-dimensional).

Thus, the columns are (small) metadata, sufficient for determining data types, and the arrays are (big) data, necessary for performing calculations.

A set of columns that together describe a single PLUR type is called a dataset description.

A set of arrays that together describe a single PLUR object is called a dataset. If (and only if) this object has type List, it may be split into partitions, numbered sublists that together describe a very large list (which might not fit on any one computer). A dataset (non-List) or dataset partition (List) is the smallest unit of data granularity: all data associated with elements in the dataset or partition must be available to perform a calculation. ("Available" doesn't necessarily mean in memory or local to a computer, but the calculation will not complete until all associated data are acquired somehow.) If there are no loop-carried dependencies, calculations on the partitions can be performed in parallel.

## Representing types as column names

Data types can be encoded, losslessly, in the names of the arrays themselves. This is for flexibility: one does not need to track metadata in addition to the named arrays themselves. For instance, one user can save a collection of objects in a simple `.npz` file, e-mail the file to another user, and the latter can explore the data without any more information.

All column names associated with a PLUR object start with a user-specified prefix. It is the user's responsibility to ensure that this prefix carves out an otherwise unused region of the namespace. If the namespace is a filesystem, an absolute path to a new directory ending in `/` would be sufficient.

The algorithm for assigning names starts with the prefix at the root of the data type tree and recursively walks over the data type, appending to the current name. Each append starts (by default) with a hyphen `-`, but this is configurable. The delimiter should be chosen so that it is distinct from field names and runtime names (alphanumeric plus underscores), and it should also avoid special characters in the namespace. For instance, filesystems place special meaning on `/` and MongoDB places special meaning on `.`.

### Structural codes

The name fragments separated by the delimiter are two-character codes, possibly followed by an alphanumeric string. At a given level (number of delimited name fragments after the prefix), the following rules apply:

   * Primitives have no special code and only one array. If the entire PLUR object consists of a primitive, there will be only one column whose name is just the prefix.
   * Lists have an offset column `Lo` and data columns starting with an `Ld` name fragment.
   * Unions have a tag column `Ut`, an offset column `Uo`, and data columns for each possible type in `Ud0`, `Ud1`, `Ud2`, etc.
   * Records have columns for each field, starting with `R_`. For instance, a record with field names `one`, `two`, `three` generates name fragments `R_one`, `R_two`, `R_three`. Anonymous tuples have implicit names `R_1`, `R_2`, etc.

Here are some examples of combining name fragments, all starting with prefix `"prefix"`.

List of floating point values `List(float64)`:

```
prefix-Lo               # list offsets
prefix-Ld               # floating point numbers
```

Record with three fields `Record(one=int32, two=float64, three=List(float64))`:

```
prefix-R_one            # integers
prefix-R_two            # floating point numbers
prefix-R_three-Lo       # list offsets
prefix-R_three-Ld       # list values
```

Union of a number and a tuple `Union(float64, Record(boolean, int32))`:

```
prefix-Ut               # union tags (integers)
prefix-Uo               # union offsets
prefix-Ud0              # floating point numbers
prefix-Ud1-R_1          # booleans
prefix-Ud1-R_2          # integers
```

List of the above `List(Union(float64, Record(boolean, int32)))`:

```
prefix-Lo               # list offsets
prefix-Ld-Ut            # union tags (integers)
prefix-Ld-Uo            # union offsets
prefix-Ld-Ud0           # floating point numbers
prefix-Ld-Ud1-R_1       # booleans
prefix-Ld-Ud1-R_2       # integers
```

To decode a set of names as a type, we start by filtering all but the names that start with the given prefix and look for the first complete set of name fragments.

   * If we find no name fragments and only one column, it is a Primitive.
   * If we find exactly one `Lo` and some `Ld` columns, it is a List. Recurse on just the `Ld` columns.
   * If we find exactly one `Ut`, exactly one `Uo`, and some columns for each `Ud0`, `Ud1`, etc., it is a Union. Recurse on each `UdN` set separately.
   * If we find a set of codes that start with `R_`, they are the fields of a Record. Recurse on each field name separately.

### Labeling codes

Thus, we have reconstructed all information about a type except for any runtime name/runtime argument labels. These involve four more codes:

   * `T_` followed by the runtime name,
   * `Td` as an "opening parenthesis" on runtime arguments,
   * `Tb` as a "closing parenthesis" on runtime arguments (`d` and `b` are visually symmetric),
   * `Tl` as a delimiter between runtime arguments (`l` visually looks like a vertical bar).

The parentheses and delimiter are alphanumeric characters, rather than `(`, `)`, and `,`, to be sure that they won't conflict with constraints on characters in the namespace.

The runtime name, possibly with arguments, simply prepends the type codes and only has the effect of labeling the type. Here are some examples, all with `"prefix"` as a prefix.

A floating point value with a type named "Meters", using the **Named(T)** label:

```
prefix-T_Named-Td-Meters-Tb-float64
```

A particle with position and momentum, where "Position" and "Momentum" are (x, y, z) Records with the same structure and different names for type safety:

```
prefix-T_Named-Td-Position-Tb-R_x-float64
prefix-T_Named-Td-Position-Tb-R_y-float64
prefix-T_Named-Td-Position-Tb-R_z-float64
prefix-T_Named-Td-Momentum-Tb-R_x-float64
prefix-T_Named-Td-Momentum-Tb-R_y-float64
prefix-T_Named-Td-Momentum-Tb-R_z-float64
```

A string encoded as UTF-8:

```
prefix-T_UTF8-Lo
prefix-T_UTF8-Ld-uint8
```

A List of strings, all encoded as UTF-8:

```
prefix-Lo
prefix-Ld-T_UTF8-Lo
prefix-Ld-T_UTF8-Ld-uint8
```

A List of nullable floating point numbers:

```
prefix-Lo
prefix-Ld-T_Optional-Lo
prefix-Ld-T_Optional-Ld-float64
```

A list of nullable strings:

```
prefix-Lo
prefix-Ld-T_Optional-Lo
prefix-Ld-T_Optional-Ld-T_UTF8-Lo
prefix-Ld-T_Optional-Ld-T_UTF8-Ld-uint8
```

A list of numbers with a pointer to the "best" one:

```
prefix-R_numbers-Lo
prefix-R_numbers-Ld-float64
prefix-R_best-T_Pointer-Td-prefix-R_numbers-Tb
```

Note that the argument to the pointer is `"prefix-T_numbers"`. This is the fully qualified name of the List, from which its `Lo` and `Ld` can be discovered. It necessarily includes delimiter characters within it, which is why special parenthesis and delimiter codes (`Td`, `Tl`, `Tb`) are necessary.

The target of the pointer could even be a different object with a different prefix. When determining which columns are necessary for a calculation, we have to follow the pointer targets and all of their dependencies. This is how event lists work: an event list is a dataset consisting of exactly two columns: a List of pointers into another List-based dataset.

For instance, if we have a dataset called `"events"`,

```
events-Lo
events-Ld-R_muons-...
events-Ld-R_jets-...
...
```

A selection on this dataset called `"skim"` would have these columns:

```
skim-Lo
skim-Ld-T_Pointer-Td-events-Tb
```

A calculation on `"skim"` would have to also get columns under the `"event"` prefix (if used) to proceed.

The same mechanism can be used to select particles within an event. For instance, `"slim"` takes a subset of muons and jets like this:

```
slim-Lo
slim-Ld-R_muons-Lo
slim-Ld-R_muons-Ld-T_Pointer-Td-events-Ld-R_muons-Tb
slim-Ld-R_jets-Lo
slim-Ld-R_jets-Ld-T_Pointer-Td-events-Ld-R_jets-Tb
```

To load `"slim"`, we see `"events-Ld-R_muons"` and `"events-Ld-R_jets"` as new prefixes and resolve their types using the standard algorithm.

## Representing hierarchical data as arrays

The algorithm for filling data in arrays has the same recursive structure as the algorithm for generating array names. We start with the root of the data type tree and follow specialized rules for Primitives, Lists, Unions, and Records.

### Primitive

To encode a Primitive, we simply append its value to the array. If an object consists of a Primitive and nothing else, it would be represented by one array containing one value.

### List

To encode a List, we put the cumulative sum of list lengths (including zero and the total sum) into the offset array (ends in `Lo`) and put its data (without respect for 



To encode a List, we append an offset to its offset array (ends in `Lo`) before moving on to its data (ends in `Ld`). The offset is the current cumulative sum of List lengths: the first is the length of the first List, the second is the sum of the lengths of the first two Lists, and the last array entry is the sum of the lengths of all Lists.

For example, a List `[3.14, 2.71, 99.9]` would be encoded as these two arrays:

```
prefix-Lo          [3]
prefix-Ld          [3.14, 2.71, 99.9]
```

and a List of Lists `[[3.14, 2.71], [], [99.9]]` would be encoded as three arrays:

```
prefix-Lo          [3]
prefix-Ld-Lo       [2, 2, 3]
prefix-Ld-Ld       [3.14, 2.71, 99.9]
```

As with Primitives, the array corresponding to the outermost structure is a singleton: this is a feature of all generators, so there will always be at least one single-element array. Walking recursively from outermost to innermost, the last element in each `Lo` indicates how many elements are in the next set of arrays. If, for some reason, a PLUR implementation is not provided with the lengths of arrays, it can deduce them by expecting the first to have length `1`, the next to have a length given by the last element of `Lo`, etc. This could be important if memory needs to be allocated for the arrays before reading them.

This structure provides random access to any List element. Suppose we want to find element `x[i][j][k]` in a `List(List(List(float64)))`:

```
[[[1.1, 2.2], [3.3]], [], [[4.4], [5.5]], [[6.6, 7.7, 8.8]], [[9.9]]]
```

For example, `x[3]` is `[[6.6, 7.7, 8.8]]`, `x[3][0]` is `[6.6, 7.7, 8.8]`, and `x[3][0][2]` is `8.8`. The expansion of this object is:

```
x-Lo               [5]
x-Ld-Lo            [2, 2, 4, 5, 6]        # cumulative sum of sizes [2, 0, 2, 1, 1]
x-Ld-Ld-Lo         [2, 3, 4, 5, 8, 9]     # cumulative sum of sizes [2, 1, 1, 1, 3, 1]
x-Ld-Ld-Ld         [1.1, 2.2, 3.3, 4.4, 5.5, 6.6, 7.7, 8.8, 9.9]
```

We start at the root `x-Lo` with an index `at := 0` (since it's a singleton). To search for subindex `i = 3`, we compute

   * `at := (if at == 0 then i else x-Lo[at - 1] + i)`

Since `at == 0` and `i == 3`, we get a new index `at := 3`. To search for subindex `j = 0`, we compute

   * `at := (if at == 0 then j else x-Ld-Lo[at - 1] + j)`

Since `at == 3` and `j == 0`, we get a new index `at := x-Ld-Lo[at - 1] + j` or `4 + 0`. To search for subindex `k = 2`, we compute

   * `at := (if at == 0 then k else x-Ld-Ld-Lo[at - 1] + k)`

Since `at == 4` and `k == 2`, we get a new index `at := x-Ld-Ld-Lo[at - 1] + k` or `5 + 2`, which is `7`. Element `7` of `x-Ld-Ld-Ld` is `8.8`, as desired.

In user code, a partially dereferenced List of Lists of Lists can be represented by its `at` value. Thus, a "List" object can be implemented as a class with one member, the `at` integer, with special methods for dereferencing, such as `operator[]`. In a static programming environment like C++, a specially-generated List class for every particular List (at each level of nesting) can hard-code the array to dereference and track only this integer. In a dynamic programming environment like Python, the same could be accomplished either with a specially-generated List class (which does not remove overhead at runtime) or by instrumenting code to track which symbols have which List type (at which level of nesting) and insert the dereferencing formula at the appropriate places. This is equivalent to a type-check and compilation pass, which is built into the C++ environment but has to be implemented manually in Python.

To return the length of a List, we compute

   * `length := (if at == 0 then x-Ld-Lo[0] else x-Ld-Lo[at] - x-Ld-Lo[at - 1]`

The special case handling for zero is because 

### Union

**To encode a Union,** 


