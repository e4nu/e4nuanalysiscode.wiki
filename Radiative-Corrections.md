This instructions provide the users with the tools to compute radiative corrections to a MC sample. 

1. Account for external radiation on the electron beam
> For instance, one can radiate a 4.32GeV electron beam on a H CLAS6 target using the following command:

```./radiate_flux --output-file radflux_H_4325MeV_simc.root --target 1000010010 --Emin 3.4 --Emax 4.35 --ebeam 4.325 --rad-model "simc" --resolution 0.0001```

> Where the model "simc" includes external radiation via the method explained in [PhysRevC.64.054610](https://journals.aps.org/prc/abstract/10.1103/PhysRevC.64.054610).
> The expected output is: 
<img width="458" alt="image" src="https://github.com/e4nu/e4nuanalysiscode/assets/36236227/a335c842-8e1f-42c3-b446-e4e7b6625b21">

> It is stored in the `radflux_H_4325MeV.root` as `hradflux`.
For bookkeeping, the standard fluxes with high precision are computed and stored here:/pnfs/genie/persistent/users/jtenavid/e4nu_files/GENIE_Files/2024Generation

- radflux_C_1161MeV.root
- radflux_C_2261MeV.root
- radflux_C_4461MeV.root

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

If the Genie gst file contains many events, the calculation takes long time. It is preferred to split the calculation and launch the jobs at the grid. To do so, you can use the ```$E4NUANALYSIS/src/scripts/submit_rad_gpvm.py``` code. Given a directory path, it will radiate all existing ```gst.root``` files within the directory.
I.e:
```
python submit_rad_gpvm.py --git-branch develop/Systematics --directory /pnfs/genie/scratch/users/jtenavid/GENIE_e4nu_Generations/2024Generation/G18_10a/RadCorr_simple/master-routine_validation_01-eScattering/ --ebeam-energy 4.325
```
The output gst.root files are stored in radcorr/ directory, whithin the specified one. One can merge all the files by:
1. ```find $PWD -type f -name '*root' | tr "\n" " " | sed "s/,$//g"```
2. ```hadd <nameof file>.gst.root -f <list_gst_separated_by_space>```