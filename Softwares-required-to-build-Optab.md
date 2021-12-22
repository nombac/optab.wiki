### Overview
The following three softwares are required to build Obtab:
- Fortran90
- MPI
- HDF5

Note that HDF5 depends on MPI, and MPI depends on Fortron90. So, install Fortran90 first, then MPI, and lastly HDF5. 
Currently the following combinations of Fortran90 and MPI are confirmed to build Optab:
|   |gfortran (11.2.0) |Intel Fortran (19.1.3.304) |
|:---|:---|:---|
|[Open MPI](https://www.open-mpi.org/) (4.1.2)| :heavy_check_mark: macOS 10.15<br> :heavy_check_mark: linux  |:heavy_check_mark: linux  |
|[MPICH](https://www.mpich.org/) (3.4.3)  |:heavy_check_mark: macOS 10.15   |  |

---

### Build instructions
- gcc-11.2.0 (on macOS)
```
$ cd gcc-11.2.0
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
$ ./configure --enable-fortran --enable-parallel CC=mpicc CXX=mpicxx FC=mpif90
$ make
$ make install
```