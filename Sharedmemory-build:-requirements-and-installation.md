
# Requirements

- CMake>=3.18.0 

- A C++ (supporting C++11) compiler: for example GNU compilers.

- BLAS/LAPACK:
  - default libs typically already exist on your machine
  - if you need to install them yourself, you can use a package manager
  - for example, OpenBLAS contains both BLAS and LAPACK: https://www.openblas.net/

- Python3, pip, numpy, scipy, pyyaml


# Install pressio-tools
```bash
export CXX=<full-path-to-your-C++-compiler>

# if you have ssh keys ready for github (--recursive is needed for git submodules)
git clone --recursive git@github.com:Pressio/pressio-tools.git
# for http: git clone --recursive https://github.com/Pressio/pressio-tools.git

cd pressio-tools
python3 setup.py install --single-node=true
```

# Run tests 
After installing:
```bash
cd pressio-tools/tests
bash runtest_onnode_only.sh
```


## Things that can go wrong

- make sure the compiler is consistent
- make sure you have Python3 and the installation is picking up the right Python distribution
- if you cannot make it work, open an issue or reach out to us
