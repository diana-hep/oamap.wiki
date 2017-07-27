This document describes how PLUR encodes **Primitives**, **Lists**, **Unions**, and **Records** as flat arrays, including the naming convention that preserves type information. It is described in a language-independent way, serving as a specification for implementing PLUR in other languages.

## Typesystem

Data types are constructed from instances of the following four generators:

**Primitive**, parameterized by bit width and interpretation, usually numerical types like "int32" or "float64". These are inherited from the underlying array system— different implementations may have different sets of available primitive types. However, all primitives must have a fixed bit width, so "string" is not a permissible primitive type. Even "UTF-8 character" is not allowed, since UTF-8 characters are variable width sequences. "UTF-32 character" and "ASCII character" are allowed, however.

Numpy provides `bool` (8-bit logical), `int8`, `uint8`, `int16`, `uint16`, `int32`, `uint32`, `int64`, `uint64` (signed and unsigned integers of various bit widths), `float32`, `float64`, `float128` (floating point types of various bit widths), `complex64`, `complex128`, `complex256` (complex floating point types; real number first). It does not include a 1-bit logical type, though such a type could be useful.

One primitive type is a subtype of another if the former represents a subset of the latter. This relies on an interpretation of the bit patterns as values. Thus, `int8` is a subtype of `int16` (because all `int8` values can be found in `int16`) but not `uint8` (because `int8` contains negative numbers and `uint8` does not). All integer values are considered subtypes of floating point values, even though some very large `int64` values don't have an exact match within `float64`, they're approximated by the `float64` value `inf`.

Boolean values (`false` and `true`) are not considered a subtype of integers: `false` is not equivalent to `0`. In a system with character types, numbers are not subtypes of characters or vice-versa, regardless of bit width.

**List**, parameterized by contained type. Lists are homogeneous, meaning that all contents of a list are identically typed, and covariant, meaning that if `X` is a subtype of `Y`, `List(X)` is a subtype of `List(Y)`.





