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

## Installation
### Installing prerequisites

As we need a quite up-to-date version of the Armadillo linear algebra package, I suggest to install most of the prerequisites from source. First download and Superlu (the sparse linear equation solver):

### Get the build-tools

    $ sudo apt-get install build-essentials 
    $ wget http://crd-legacy.lbl.gov/~xiaoye