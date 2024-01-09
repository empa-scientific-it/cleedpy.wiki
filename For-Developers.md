# Compiling the source code

## Prerequisites

To compile the C code make sure to have installed:

- a C compiler suite (e.g. `gcc`, `clang`)
- CMake v3.5 (at least)
- OpenBLAS library, including headers. On a Linux machine, this requires installing the corresponding `*-dev` (e.g., `libopenblas-dev`) package with your preferred package manager

## Compilation
From the root directory of the `cleedpy` project:

```bash
cd ./cleedpy/cleed    # root directory of the C project
cmake -S . -B build   # configure the project in the `build` directory
cmake --build build   # build the project
```

However, if the if the OpenBLAS library is installed in a non-standard path, you might need to set the `CMAKE_PREFIX_PATH` variable.
For instance, when using Brew on macOS to install the library:

```bash
cmake -S . -B build -DCMAKE_PREFIX_PATH="/opt/homebrew/opt/openblas"
```

If you compiled the [OpenBLAS](https://github.com/OpenMathLib/OpenBLAS) from scratch and installed it using `sudo make install`, most probably you can find it under `/opt/OpenBLAS/`.