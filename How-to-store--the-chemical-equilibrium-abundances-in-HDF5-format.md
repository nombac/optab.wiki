The HDF5 file of the chemical equilibrium abundances should have the following structure:
* `eos.h5`
  * `n_layer` (no. of dim = 1, dim. size = 1, data type = 32bit integer): number of layers
  * `n_species` (no. of dim = 1, dim. size = 1, data type = 32bit integer): dimension of the species array = 11000
  * `species` (no. of dim = 1, dim. size = 11000, data type = String, length = 16, padding = H5T_STR_SPACEPAD, cset = H5T_CSET_ASCII): species symbols
  * `temp` (no. of dim = 1, dim. size = `n_layer`, data type = 64-bit floating-point): temperature
  * `pres` (no. of dim = 1, dim. size = `n_layer`, data type = 64-bit floating-point): pressure
  * `rho` (no. of dim = 1, dim. size = `n_layer`, data type = 64-bit floating-point): mass density
  * `ndens` (no. of dim = 2, dim. size = `n_layer` x `n_species`, data type = 64-bit floating-point): number density of species

The above file can be created by the following piece of Fortran90 code with HDF5 library (see for example, [convert_FastChem.F90](https://github.com/nombac/optab/blob/main/eos/src/convert_FastChem.F90). Here, `jmax` is the number of layers and `NUMBER_SPECIES_ARRAY = 11000` is the dimension of the species array.
```
  dim1 = [1]
  CALL h5LTmake_dataset_f(file_id, 'n_layer', 1, dim1, H5T_STD_I32LE, jmax, error)
  CALL h5LTmake_dataset_f(file_id, 'n_species', 1, dim1, H5T_STD_I32LE, NUMBER_SPECIES_ARRAY, error)
  dim1 = [jmax]
  CALL h5LTmake_dataset_f(file_id, 'temp', 1, dim1, H5T_IEEE_F64LE, temp, error)
  CALL h5LTmake_dataset_f(file_id, 'pres', 1, dim1, H5T_IEEE_F64LE, pres, error)
  CALL h5LTmake_dataset_f(file_id, 'rho' , 1, dim1, H5T_IEEE_F64LE, rho , error)
  dim2 = [NUMBER_SPECIES_ARRAY,jmax]
  CALL h5LTmake_dataset_f(file_id, 'ndens', 2, dim2, H5T_IEEE_F64LE, n, error)

  dim1 = [NUMBER_SPECIES_ARRAY]
  CALL H5Tcopy_f(H5T_FORTRAN_S1, filetype, error)
  CALL H5Tset_size_f(filetype, sdim, error)
  CALL h5screate_simple_f(1, dim1, space_id, error)
  CALL h5dcreate_f(file_id, 'species', filetype, space_id, data_id, error)
  f_ptr = C_LOC(term(1)(1:1))
  CALL H5Dwrite_f(data_id, filetype, f_ptr, error);
  CALL h5Dclose_f(data_id, error)
  CALL h5Sclose_f(space_id, error)
  CALL H5Tclose_f(filetype, error)
```