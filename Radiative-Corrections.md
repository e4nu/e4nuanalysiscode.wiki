This instructions provide the users with the tools to compute radiative corrections to a MC sample. 

1. Account for external radiation on the electron beam
> For instance, one can radiate a 4.32GeV electron beam on a H CLAS6 target using the following command:

```./radiate_flux --output-file radflux_H_4320MeV.root --target 1000010010 --Emin 3.4 --Emax 4.35 --ebeam 4.32 --rad-model "simc"```

> Where the model "simc" includes external radiation via the method explained in [PhysRevC.64.054610](https://journals.aps.org/prc/abstract/10.1103/PhysRevC.64.054610).
> The expected output is: 
<img width="495" alt="image" src="https://github.com/e4nu/e4nuanalysiscode/assets/36236227/8cd9e13a-dab3-454f-939a-b6be75272cad">

> It is stored in the `radflux_H_4320MeV.root` as `hradflux`.

2. Generate GENIE events with "radiated"-flux
3. Apply radiation weights (vertex, vacuum, Bremsstrahlung) to event
4. Correct outgoing electron for external radiation