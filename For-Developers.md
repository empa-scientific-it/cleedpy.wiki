# Compiling the source code

## Prerequisites

To compile the C code make sure to have installed:

- a C compiler (e.g. `gcc`, `clang`)
- CMake >= v3.5
- [OpenBLAS](https://github.com/OpenMathLib/OpenBLAS) library, including the header files (e.g., `cblas.h`). On a Linux machine, this requires installing the corresponding `*-dev` (e.g., `libopenblas-dev`) package with your preferred package manager

## Compilation
From the root directory of the `cleedpy` project:

```bash
cd ./cleedpy/cleed    # root directory of the C project
cmake -S . -B build   # configure the project in the `build` directory (created if necessary)
cmake --build build   # build the project
```

To better handle non-standard paths of the OpenBLAS library, it's recommended to set the environment variable `OpenBLAS` (case-sensitive).
For instance, if Brew on macOS was used to install the library:

```bash
export OpenBLAS="/opt/homebrew/opt/openblas"
cmake -S . -B build
```

Setting the `OpenBLAS` environment variable is also strongly recommended when installing the package via `pip`.