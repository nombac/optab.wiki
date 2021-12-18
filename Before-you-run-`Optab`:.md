1. Build the opacity source database for `Optab`. See [`database/README.md`](database/README.md) for insturction. The opacity sources currently implemented are:
    - Line absorption
      - Atomic lines
        - [Kurucz](http://kurucz.harvard.edu/)
      - Molecular lines
        - [HITRAN](https://hitran.org/)
        - [Exomol](https://www.exomol.com/)
    - Continuum absorption
      - Bremsstrahlung
        - [van Hoof et al. (2014)](https://doi.org/10.1093/mnras/stu1438)
        - [John (1988)](https://ui.adsabs.harvard.edu/abs/1988A&A...193..189J): H<sup>-</sup>
        - [John (1975)](https://doi.org/10.1093/mnras/172.2.305): H<sub>2</sub><sup>-</sup>
      - Photoionization
        - [Verner & Yakovlev (1995)](https://ui.adsabs.harvard.edu/abs/1995A&AS..109..125V)
        - [Verner et al. (1996)](https://ui.adsabs.harvard.edu/abs/1996ApJ...465..487V)
        - [Mathisen's compilation](https://inis.iaea.org/search/search.aspx?orig_q=RN:16033032)
        - [TOPbase](http://cdsweb.u-strasbg.fr/topbase/topbase.html)
        - [Ohmura & Ohmura (1960)](https://doi.org/10.1103/PhysRev.118.154): H<sup>-</sup>
        - [Yan et al. (2001)](https://iopscience.iop.org/article/10.1086/322775): H<sub>2</sub>
      - Collision-induced absorption (EXPERIMENTAL)
        - [HITRAN](https://hitran.org/cia/)
    - Scattering
      - Thomson scattering
      - Rayleigh scattering
        - [Lee (2005)](https://doi.org/10.1111/j.1365-2966.2005.08859.x): H
        - [Rohrmann (2017)](https://doi.org/10.1093/mnras/stx2440): He
        - [Tarafdar & Vardya (1973)](https://doi.org/10.1093/mnras/163.3.261): H<sub>2</sub>

2. Prepare a chemical abundance table that consists of sets of *P* (pressure), *T* (temperature), and *N<sub>i</sub>* (number density of species *i*) like below, and convert it to a specific HDF5 file to be read by `Optab`.

   | P [bar] | T[K] | N<sub>H </sub> [cm<sup>-3</sup>] | N<sub>e</sub> [cm<sup>-3</sup>] | ...  |
   | ---------------- | ---------------- | ---------------- | ---------------- | ---- |
   | 1.0000000000e-12 | 2.5200000000e+03 | 2.6461950252e+06 | 2.9824566824e+02 | ...  |
   | 3.1622776602e-11 | 2.5200000000e+03 | 8.3691983426e+07 | 8.4813733226e+03 | ...  |
   | ...              | ...              | ...              | ...              | ...  |

    The easiest way to do this is to use public chemical equilibrium solvers [`FastChem`](https://github.com/exoclime/FastChem) or [`TEA`](https://github.com/dzesmin/TEA) since `Optab` has conversion codes for their outputs in `eos/src/`. By consulting those codes, it is not difficult to write a conversion code for your own chemical equilibrium solver's output.