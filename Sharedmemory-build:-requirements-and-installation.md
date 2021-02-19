
# Requirements

- CMake 3.18.0 or newer

- A C++ (supporting C++14) compiler: for example GNU compilers.

- BLAS/LAPACK:
  - default libs typically already exist on your machine
  - if you need to install them yourself, you can use a package manager
  - for example, OpenBLAS contains both BLAS and LAPACK: https://www.openblas.net/

- Python3, pip, numpy, scipy


# Installing pressio-tools

Proceed as follows:
```bash
export CXX=<full-path-to-your-C++-compiler>

# if you have ssh keys ready for github (--recursive is needed for git submodules)
git clone --recursive git@github.com:Pressio/pressio-tools.git
# for http: git clone --recursive https://github.com/Pressio/pressio-tools.git

cd pressio-tools
python3 setup.py build
python3 setup.py install
```

### Things that can go wrong

- check that the Trilinos found BLAS/LAPACK
- make sure the compilers used in all steps are consistent
- if you cannot make it work, open an issue or reach out to us
