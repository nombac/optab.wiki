1. Build the opacity source database. See [Opacity source databases](https://github.com/nombac/optab/wiki/Opacity-source-databases) for instruction. 
2. Prepare a chemical abundance table that consists of sets of *P* (pressure), *T* (temperature), and *N<sub>i</sub>* (number density of species *i*) like below, and convert it to a specific HDF5 file to be read by `Optab`. See [How to store chemical abundances in HDF5 format](https://github.com/nombac/optab/wiki/How-to-store--chemical-abundances-in-HDF5-format) for instruction.

   | P [bar] | T[K] | N<sub>H </sub> [cm<sup>-3</sup>] | N<sub>e</sub> [cm<sup>-3</sup>] | ...  |
   | ---------------- | ---------------- | ---------------- | ---------------- | ---- |
   | 1.0000000000e-12 | 2.5200000000e+03 | 2.6461950252e+06 | 2.9824566824e+02 | ...  |
   | 3.1622776602e-11 | 2.5200000000e+03 | 8.3691983426e+07 | 8.4813733226e+03 | ...  |
   | ...              | ...              | ...              | ...              | ...  |

    The easiest way to do this is to use public chemical equilibrium solvers [`FastChem`](https://github.com/exoclime/FastChem) or [`TEA`](https://github.com/dzesmin/TEA) since `Optab` has conversion codes for their outputs. By consulting those codes, it is not difficult to write a conversion code for your own chemical equilibrium solver's output.