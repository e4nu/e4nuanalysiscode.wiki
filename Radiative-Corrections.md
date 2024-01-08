This instructions provide the users with the tools to compute radiative corrections to a MC sample. 

1. Account for external radiation on the electron beam
> For instance, one can radiate a 4.32GeV electron beam on a H CLAS6 target using the following command:

```./radiate_flux --output-file radflux_H_4325MeV.root --target 1000010010 --Emin 3.4 --Emax 4.35 --ebeam 4.325 --rad-model "simc"```

> Where the model "simc" includes external radiation via the method explained in [PhysRevC.64.054610](https://journals.aps.org/prc/abstract/10.1103/PhysRevC.64.054610).
> The expected output is: 
<img width="495" alt="image" src="https://github.com/e4nu/e4nuanalysiscode/assets/36236227/8cd9e13a-dab3-454f-939a-b6be75272cad">

> It is stored in the `radflux_H_4325MeV.root` as `hradflux`.

2. Generate GENIE events with "radiated"-flux. In the example above, we use a Q2min of 0.8 GeV2.

```
python eAScatteringGridSubmitter.py --jobs-topdir <Your_directory_scratch> --total-xsec <path_to_xsec> --config-dir /pnfs/genie/persistent/users/jtenavid/e4nu_files/e4nu-GENIE-config --probe-list 11 --e-ntotevents <N_events_to_run> --flux <path>/radflux_H_4325MeV.root,hradflux --e-minenergy-fluxrange 3.4 --e-maxenergy-fluxrange 4.35 --starting-point 4 --no-ghep-output --gst-output --tune <TUNE> --e-tgt-list 1000010010 --store-comitinfo --subjob-disk 3GB --subjob-memory 3GB --mainjob-memory 10GB --mainjob-disk 10GB --git-location https://github.com/e4nu/Generator_Rad_Q2_08.git --submit-jobs
```

to generate the equivalent plot without radiation effects simply run:

```
python eAScatteringGridSubmitter.py --jobs-topdir <Your_directory_scratch> --total-xsec <path_to_xsec> --config-dir /pnfs/genie/persistent/users/jtenavid/e4nu_files/e4nu-GENIE-config --probe-list 11 --e-ntotevents <N_events_to_run> --ebeam-energy 4.325 --starting-point 4 --no-ghep-output --gst-output --tune <TUNE> --e-tgt-list 1000010010 --store-comitinfo --subjob-disk 3GB --subjob-memory 3GB --mainjob-memory 10GB --mainjob-disk 10GB --git-location https://github.com/e4nu/Generator_Rad_Q2_08.git --submit-jobs
```

3. Apply radiation weights (vertex, vacuum, Bremsstrahlung) to event and correct outgoing electron for external radiation using [./process_radweights](https://github.com/e4nu/e4nuanalysiscode/blob/develop/Systematics/src/apps/process_radweights.cxx)

```
./process_radweights --input-gst-file /pnfs/genie/persistent/users/jtenavid/e4nu_files/GENIE_Files/EventGeneration/G18_10a_00_000/RadFlux_G18_10a_H_4320MeV.gst.root --target 1000010010 --true-EBeam 4.325
```