### Requirements:
- Fortran90: [GNU Fortran](https://gcc.gnu.org/) or Intel Fortran
- MPI: [Open MPI](https://www.open-mpi.org/) or [MPICH](https://www.mpich.org/)
- [HDF5](https://www.hdfgroup.org/solutions/hdf5/)

You need to have the above softwares (or their equivalents) installed on your system. Note that HDF5 depends on MPI, and MPI depends on Fortron90. So, install Fortran90 first, then MPI, and lastly HDF5. Currently the following combinations of software versions are confirmed to build Optab:
  - macOS 10.15 (Intel), gfortran-11.2.0, openmpi-4.1.1 or mpich-3.4.3, hdf5-1.12.1
  - macOS 11.6, 12.1 (Apple Silicon), MacPorts `hdf5 +gfortran+openmpi`
  - macOS 12.1 (Intel), gfortran-12.0.0, openmpi-4.1.2, hdf5-1.12.1
  - RedHat 7.3, Intel Fortran (19.1.3.304), openmpi-4.1.2, hdf5-1.12.1
  - CentOS 7.8, gfortran-11.2.0, openmpi-4.1.2, hdf5-1.12.1

---

### Source directories:
- `src/`: source codes of `optab`
- `eos/src/`: source codes for making HDF5 chemical abundance tables read by `optab`
- `database/src/`: source codes for making HDF5 opacity databases read by `optab`

### Build steps:
1. Go to each source directory and review `Makefile` for the following variables to modify them if necessary:
    ```makefile
    OPENMPI = /opt/local
    HDF5 = /opt/local
    FFLAGS = -Wall #-fbounds-check
    ```
2. Type `make` to build the executable(s):
    ```bash
    $ make
    ```
---

### Requisites build notes
- gcc-12.0.0 (macOS 12.1; Intel)
```
$ cd gcc
$ ./contrib/download_prerequisites
$ mkdir build
$ cd build
$ ../configure --enable-checking=release --enable-languages=c,c++,fortran --disable-multilib --with-sysroot=/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk
$ make
$ make install
```

- mpich-3.4.3 (+gfortran)
```
$ cd mpich-3.4.3
$ ./configure --enable-fortran=yes F77=gfortran FC=gfortran CC=gcc CXX=g++ FFLAGS=-fallow-argument-mismatch
$ make
$ make install
```
- openmpi-4.1.2 (+ifort)
```
$ cd openmpi-4.1.2
$ ./configure --enable-mpi-fortran CC=icc CXX=icpc FC=ifort
$ make
$ make install
```

- hdf5-1.12.1
```
$ cd hdf5-1.12.1
$ ./configure --enable-fortran --enable-parallel --prefix=/usr/local CC=mpicc CXX=mpicxx FC=mpif90
$ make
$ make install
```