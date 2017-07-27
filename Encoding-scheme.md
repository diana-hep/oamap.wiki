## About this document

This document describes how **PLUR** encodes **Primitives**, **Lists**, **Unions**, and **Records** as flat arrays, including the naming convention that preserves type information. It is described in a language-independent way, serving as a specification for implementing PLUR in other languages.

## Typesystem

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

   * No meaning is associated with the order of types given by the user and duplicates are eliminated: they are a set.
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





