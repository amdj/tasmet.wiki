## Prerequisites
The following packages are assumed to be available:
### Linux
- Git (to clone the repository)
- *Optional* SWIG
- A compiler, such as gcc or LLVM
- SuperLU
- Armadillo (the linear algebra package used) >= 5.0 as we use the SuperLU solver from within Armadillo
- Python or IPython (preferrably IPython notebook)
- In the future: Qt4 libraries for a small GUI

### Windows
At this point, I have not done any testing for windows. The best thing to suggest is to install a linux image in a virtual machine (VM) (i.e. VirtualBox) and install TaSMET in this VM.

## Installation from source
### Installing prerequisites

As we need a quite up-to-date version of the Armadillo linear algebra package, I suggest to install most of the prerequisites from source. First download and Superlu (the sparse linear equation solver):

* Install some build dependencies
  We also need a Fortran compiler to compile the OpenBLAS linear algebra package. 
* Install openblas
    wget http://github.com/xianyi/OpenBLAS/archive/v0.2.14.tar.gz
    tar xf v0.2.14.tar.gz
    cd OpenBLAS-0.2.14
    make PREFIX=/usr/local
    sudo make install

