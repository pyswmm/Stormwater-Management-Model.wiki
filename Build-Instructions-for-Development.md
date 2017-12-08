**This is a work in progress!**

---

# I.a. Development environment (Normal Workflow)

## A.) Windows 

### Install Dependencies

- Visual Studio C++ 10. Link to download
- Install CMake >= `<VERSION>` Link to download
- Python 3.4. Link to download
- Install the nrtest dependencies..... Links to download

### Building
To build SWMM then run:

```
$ cmake -G "Visual Studio <VERSION>" -DCMAKE_INSTALL_PREFIX:PATH=output -DCMAKE_BUILD_TYPE:STRING=Release
```

### Running

```
$ run-swmm --help
```

## B.) Linux

### Install Dependencies
- Build dependencies... gcc >=  libgcc >=
- cmake
- Install the nrtest dependencies..... Links to download

#### On Debian (.deb) based systems you can use
```
$ sudo apt install ...
```

#### On Centos (.rpm) based systems you can use

```
$ sudo yum install ...
```

### Building

```
$ cmake -DCMAKE_INSTALL_PREFIX=$PREFIX -DCMAKE_BUILD_TYPE:STRING=Release ..
$ make -j $CPU_COUNT
$ make install
```

### Running

```
$ run-swmm --help
```

## C.) OSX 

### InstallDependencies
- Clang version >= ??? or
- gcc version >= ???
- cmake
- Install python and the nrtest dependencies..... Links to download or commands

#### If using Homebrew
```
$ brew install ...
```

### Building

```
$ cmake -DCMAKE_INSTALL_PREFIX=$PREFIX -DCMAKE_BUILD_TYPE:STRING=Release ..
$ make -j $CPU_COUNT
$ make install
```

### Running

```
$ run-swmm --help
```

# I.b. Development environment (If using conda)

## A.) Windows

### Install Dependencies
- Visual Studio C++ 8 for python 2.7. Link to download
- Visual Studio C++ 10 for python 3.4. Link to download
- Visual Studio C++ 14 for Python 3.5 and 3.6. Link to download

Then you can create a development environment with all the dependencies, activate and build from there.

```
$ conda create -n swmmdev cmake conda-build python=<2.7, 3.4, 3.5, 3.6> nrtest ... <any other thing needed for testing>
```

Activate the environment:

```
$ activate swmmdev
```

### Building (with conda-build)

```
(swmmdev) $ conda-build conda.recipe
(swmmdev) $ conda install libswmm --use-local
```

### Running

```
(swmmdev) $ run-swmm --help
```

### B.) OSX and Linux

### Install Dependencies
- Gcc... (provided as conda packages...)
- cmake (conda package)
- python (conda package ...)

Create environment:
```
$ conda create -n swmmdev cmake conda-build gcc libgcc python=<ANY VERSION> nrtest ... <any other thing needed for testing>
```

Activate the environment:

```
$ source activate swmmdev
```

### Building (with conda-build)

```
(swmmdev) $ conda-build conda.recipe
(swmmdev) $ conda install libswmm --use-local
```

### Running

```
(swmmdev) $ run-swmm --help
```

# II. If you are developing for PySwmm

If you are developing for PySwmm you need to install these versions to work with [how python is compiled](https://wiki.python.org/moin/WindowsCompilers) on different platforms:

## A.) Windows

### Python 2.7
- Visual Studio C++ 9 for Python 2.7. Link to download
- Python 2.7. Link to download

### Python 3.4
- Visual Studio C++ 10 for Python 3.4. Link to download
- Python 3.4. Link to download.

### Python 3.5 and 3.6
- Visual Studio C++ 14 for Python 3.5 and 3.6. Link to download
- Python 3.5. Link to download
- Python 3.6. Link to download

## B.) Linux

....

## C.) OSX

....


# III. Regression Testing

To execute regression tests run:

```
$ python <script...>
```

# IV. Unit tests

To execute unit tests run:

```
$ python <script...>
```
