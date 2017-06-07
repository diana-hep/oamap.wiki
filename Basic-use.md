# Organization

```
├── README.md
└── shredtypes             someday a PyPI package
    ├── typesystem         module for defining type systems in layers
    │   ├── defs.py        base classes and common functions
    │   ├── lr.py          LR for the list-record layer; will become LRUP for
    |   |                      list-record-union-pointer in one layer
    │   ├── np.py*         primitive types layer from Numpy dtypes
    │   └── fromdata.py    functions for inferring a type from given Python data
    ├── flat               module for handling flat arrays
    │   ├── defs.py        base classes and common functions
    │   ├── names.py       managing names in the flat array namespace
    │   └── np.py*         Numpy as the flat arrays
    └── shred.py*          turning objects into flat arrays and back again

*Numpy dependencies are isolated within these three submodules.
```

# Defining types

```
from shredtypes.typesystem.np import *
from shredtypes.typesystem.lr import *
```

Primitives from `typesystem.np` have the same names as Numpy dtypes:
   * `uint8` 8-bit unsigned
   * `int32` 32-bit integer
   * `float64` IEEE double
   * `complex128` complex because Numpy has this feature, so we inherit it.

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








