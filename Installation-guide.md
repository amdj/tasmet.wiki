## Prerequisites
The following packages are assumed to be available:
### Linux
- Git (to clone the repository)
- SWIG
- A compiler, such as gcc or LLVM
- SuperLU
- Armadillo (the linear algebra package used) >= 5.0 as we use the SuperLU solver from within Armadillo
- Python or IPython (preferrably IPython notebook)
- In the future: Qt4 libraries for a small GUI

### Windows
At this point, I have not done any testing for windows. The best thing to suggest is to install a linux image in a virtual machine (VM) (i.e. VirtualBox) and install TaSMET in this VM.

## Installation from source
### Installing prerequisites
#### Arch linux

In the future, we will provide a PKGBUILD for Arch linux, which I will upload to the AUR. Presumed you have [yaourt](https://wiki.archlinux.org/index.php/Yaourt) installed, execute the following:

     $ yaourt -S armadillo git swig python-numpy

This will install all prerequisites required for TaSMET. Do not forget to optimize the code by setting the proper flags in /etc/makepkg.conf.

#### Ubuntu
The current guide has been tested on Ubuntu 14.10. Ubuntu unfortunately does not provide a recent enough version of [Armadillo](http://arma.sourceforge.net/). Therefore, we have to donwload and install SuperLU and Armadillo manually. First install OpenBLAS, SuperlU, git, python-numpy, python-dev and cmake:

    $ sudo apt-get install libopenblas-base libsuperlu4 libsuperlu-dev cmake git python-numpy python-dev

Unfortunately, the provided Swig version is too old to generated the wrapper code for TaSMET. Therefore we install a recent Swig version from source:

    $ wget http://sourceforge.net/projects/swig/files/swig/swig-3.0.7/swig-3.0.7.tar.gz
    $ tar xvzf swig-3.07.tar.gz
    $ cd swig-3.07
    $ wget http://sourceforge.net/projects/pcre/files/pcre/8.37/pcre-8.37.tar.gz
    $ Tools/build_pcre.sh
    $ ./configure
    $ make
    $ sudo make install # will install in /usr/local
    $ Tools/pc

Then install Armadillo from source:

    $ wget http://sourceforge.net/projects/arma/files/armadillo-6.100.0.tar.gz
    $ tar xf armadillo-6.100.0.tar.gz
    $ cd armadillo-6.100.0
    $ cmake .
    $ sudo make install

Please make sure libsuperlu-dev is present before building Armadillo, otherwise the header files of Armadillo won't be configured properly.

### Installing TaSMET

    git clone --recursive https://github.com/amdj/tasmet.git
    cd tasmet

The next step is to customize the CMakeLists.txt file. This file can be used to configure the compilation process. The TaSMET software has been tested with both Python version 2 (2.7) and 3 (3.4). When more than one Python version is installed, the for example the line

    # set(TaSMET_PY_VERSION "2.7")

can be uncommented. In case this is not done, CMake will let TaSMET link against the most recent Python version.

#### Local installation
A installation for the current user only is possible by running the script `install_local.py`:

     $ python install_local.py

This will compile the code, create a directory `~/bin/TaSMET` and will add that to the `PYTHONPATH` variable in the `.bashrc` file. This way, the software can be runned without system-wide modifications.

#### System wide installation
A system-wide installation can be done with

    $ cmake .
    $ make -j4 # Where 4 is the number of processors
    $ sudo make install

This will install all files to the system `site-packages` directory.

# Testing the installation
When all went well, the installation can be tested with

    $ python -c "import TaSMET"
