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
   * The set of possibilities may contain subtype-supertype relationships. For example, `Union(int32, float64)` is valid even though any value that is an `int32` is also a `float64`. That way, the values that _can be_ represented as integers _are_ represented as integers. This is even more important for subtype-supertype relationships among records: `Union(Record(x=X), Record(x=X, y=Y))` saves both fields for objects that have them and only one field for objects that don't.

Unlike the C language, PLUR Unions are tagged, meaning that there's a runtime value specifying which type a particular object belongs to. 








