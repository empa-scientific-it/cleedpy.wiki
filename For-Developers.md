# Compiling the source code.

To compile the C part of the code make sure to have `cmake` installed.
Usually, it is enough to run the following:

```bash
cmake -S . -B build
```

However, if the if the OpenBLAS library is installed in a non-standard path, one needs to set the `CMAKE_PREFIX_PATH` variable.
For instance, when using Brew on macOS to install the library:

```bash
cmake -S . -B build -DCMAKE_PREFIX_PATH="/opt/homebrew/opt/openblas"
```

If you compiled the [OpenBLAS](https://github.com/OpenMathLib/OpenBLAS) from scratch and installed it using `sudo make install`, most probably you can find it under `/opt/OpenBLAS/`.