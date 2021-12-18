- Requirements:
  - [GNU Fortran](https://gcc.gnu.org/) (10.3.0)
  - [Open MPI](https://www.open-mpi.org/) (4.1.1)
  - [HDF5](https://www.hdfgroup.org/solutions/hdf5/) (1.12.1)

  You need to have the above softwares (or their equivalents) installed on your system. The numbers in the parentheses are the versions confirmed to work with `Optab` while other versions should also work unless not too old.

- Source directories:
  - `src/`: source codes of `optab`
  - `eos/src/`: source codes for making HDF5 chemical abundance tables read by `optab`
  - `database/src/`: source codes for making HDF5 opacity databases read by `optab`

- Build steps:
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