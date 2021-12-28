### Overview
The following three softwares are required to build Obtab:
- Fortran90
- MPI
- HDF5

Note that HDF5 depends on MPI, and MPI depends on Fortron90. So, install Fortran90 first, then MPI, and lastly HDF5. 
Currently the following combinations of software versions are confirmed to build Optab:
- macOS 10.15 (Intel), gfortran-11.2.0, openmpi-4.1.1, hdf5-1.12.1
- macOS 10.15 (Intel), gfortran-11.2.0, mpich-3.4.3, hdf5-1.12.1
- macOS 11.6, 12.1 (Apple Silicon), gfortran-darwin-arm64 (12.0.0), openmpi-4.1.2, hdf5-1.12.1
- macOS 12.1 (Intel), gfortran-12.0.0, openmpi-4.1.2, hdf5-1.12.1
- RedHat 7.3, Intel Fortran (19.1.3.304), openmpi-4.1.2, hdf5-1.12.1
- CentOS 7.8, gfortran-11.2.0, openmpi-4.1.2, hdf5-1.12.1

---

### Requisites build notes
- gcc-12.0.0 (macOS 12.1; [Intel](https://gcc.gnu.org/git.html), [Apple Silicon](https://github.com/iains/gcc-darwin-arm64))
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