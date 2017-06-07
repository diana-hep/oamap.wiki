# Organization

```
├── README.md
└── shredtypes             someday a PyPI package
    ├── typesystem         module for defining type systems in layers
    │   ├── defs.py        base classes and common functions
    │   ├── lr.py          LR for the list-record layer; someday LRUP for
    |   |                      list-record-union-pointer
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

