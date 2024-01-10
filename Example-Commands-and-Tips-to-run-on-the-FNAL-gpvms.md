# Configuration
The e4nu configuration for all jobs is available in git-hub: [https://github.com/e4nu/e4nu-GENIE-config/tree/main](https://github.com/e4nu/e4nu-GENIE-config/tree/main). Clone it in your working directory.

# Running splines - tips 

The main complication when running splines is that EMRES on neutron and proton takes a very long time to be computed. This can be optimised by removing resonances on the calculation. If you want to keep all the resonances, it is recommended to first run the splines on free nucleons, and once it is computed, run the rest. Examples are given in the next section.

# Examples to run splines
## Free nucleon splines
Important inputs:
* `--git-location https://github.com/e4nu/Generator_Rad.git`: use correct Generator build
* `--E-e-maxsplines 10 --N-e-knots 50  `: optimised for CLAS6 purposes
* `--stopping-point 1 `: only running for free nucleons first

```
python eAScatteringGridSubmitter.py --git-location https://github.com/e4nu/Generator_Rad.git --jobs-topdir /pnfs/genie/scratch/users/jtenavid/MCGenerations/G18_10a_00_000_splines/Rad/Q2_def/ --config-dir /pnfs/genie/scratch/users/jtenavid/MCGenerations/G18_10a_00_000_splines/Rad/e4nu-GENIE-config/  --probe-list 11 --e-tgt-list 1000060120,1000200400,1000080160,1000010010,1000010020,1000200480 --E-e-maxsplines 10 --N-e-knots 50 --stopping-point 1 --tune G18_10a_00_000 --job-lifetime-vN 15 --subjob-memory 2GB --subjob-disk 2GB --mainjob-lifetime 17
```

with Q2 min of 0.1 GeV :
```
python eAScatteringGridSubmitter.py --git-location https://github.com/e4nu/Generator_Rad_Q2_01.git --jobs-topdir /pnfs/genie/scratch/users/jtenavid/MCGenerations/G18_10a_00_000_splines/Rad/Q2_01/ --config-dir /pnfs/genie/scratch/users/jtenavid/MCGenerations/G18_10a_00_000_splines/Rad/e4nu-GENIE-config/  --probe-list 11 --e-tgt-list 1000060120,1000200400,1000080160,1000010010,1000010020,1000200480 --E-e-maxsplines 10 --N-e-knots 50 --stopping-point 1 --tune G18_10a_00_000 --job-lifetime-vN 15 --subjob-memory 2GB --subjob-disk 2GB --mainjob-lifetime 17
```

### With Radiative Corrections (and Q2 cuts)

## Splines on nuclei

# Running events from a spline
To run events from a pre-computed spline you must:
1. Provide path to total xsec file with `--total-xsec <FILE_LOC>/<FILE_NAME>`
2. Change the starting point to event generation (4) ` --starting-point 4`
3. Indicate the total number of events to run `--e-ntotevents <N_EVENTS>`
4. As well as the number of events per run (it is parallelised into different runs): `--nmaxevents 300000` when running G18, `--nmaxevents 200000` or less for SuSAv2 CMC.
5. Probe and target pdg: `--probe-list 11 --e-tgt-list 1000060120` for electron on Carbon
6. Beam energy `--ebeam-energy <BEAM_E>`
7. To get only the gst.root output: `--no-ghep-output --gst-output`. It will convert ghep into gst, but only gst is stored in your folder. 
8. There's options specific to the grid. 
* `--job-lifetime-generation` sets a time for the jobs running. For events 6h should be more than enough. It should take much less than that. 
* `--job-memory-generation` and `--job-disk-generation` set the memory/disk space to use. 
* `--config-dir` pointing to your configuration files. For all e4nu jobs, point it to <OUTPUT_DIR>/e4nu-GENIE-config/, where e4nu-GENIE-config/ is a directory cloned from [https://github.com/e4nu/e4nu-GENIE-config/tree/main](https://github.com/e4nu/e4nu-GENIE-config/tree/main).

Example:
```
python eAScatteringGridSubmitter.py --jobs-topdir <OUTPUT_DIR> --tune G18_10a_00_000 --total-xsec /pnfs/genie/scratch/users/jtenavid/MCGenerations/TestCarbonAdi/G18_10a_nuclei_Q2_def_total_xsec.xml --starting-point 4 --e-ntotevents 1000000 --nmaxevents 300000 --probe-list 11 --e-tgt-list 1000060120 --ebeam-energy 0.56 --no-ghep-output --gst-output --job-lifetime-generation 6 --subjob-memory 3GB --subjob-disk 3GB --config-dir <OUTPUT_DIR>/e4nu-GENIE-config/
```

# SuSAv2 Events
There's complications when running `GEM21_11a_00_000` tune (SuSAv2 based configuration) when running events. The complication arises from the fact that the event generation output is bigger than the corresponding one for G18_10a. To succeed running the events, it is very important to turn off all warning, info messages. To turn it off, add the config/Messenger.xml file to your config/ directory. Edit it so only ERRORS are reported. **This is already handled in e4nu-GENIE-config/**.

This will avoid all your jobs to get on hold, but it might still happen. To avoid it, try to increase the memory allocated to each job. 
* `--subjob-memory` and `--subjob-disk` set to 5GB for each case. 
* `--mainjob-memory` and `--mainjob-disk` to 30 GB. 
If some individual jobs get on hold, simply resubmit them again. 
Also reduce the amount of events per file: 
* `--nmaxevents 200000` or less

# Custom Q2 cut
You can use the scripts in `$GENIE/src/scripts/production/python`. There's a forked version of GENIE in the e4nu organization with the 0.4 or 0.8 Q2 minimum kinematic cut. Find an example as follows:

```
python eAScatteringGridSubmitter.py  --tune G18_10a_00_000 --git-location https://github.com/e4nu/Generator_Q08.git --jobs-topdir /pnfs/genie/scratch/users/jtenavid/MCGenerations/CLAS12Inclusive/Hydrogen/E6GeV/ --config-dir /pnfs/genie/scratch/users/jtenavid/DUNE/LarryFiles/config/  --probe-list 11 --e-tgt-list 1000010010,1000060120,1000010020,1000180400 --N-e-knots 50 --E-e-maxsplines 10 --stopping-point 4 --store-comitinfo --config-dir <OUTPUT_DIR>/e4nu-GENIE-config/
```

This will create the splines up to 10 GeV for H, D, C and Ar. 

# Run events with radiative corrections 
```
python eAScatteringGridSubmitter.py --jobs-topdir /pnfs/genie/scratch/users/jtenavid/GENIE_e4nu_Generations/G18_10a/AdiRad/ --total-xsec /pnfs/genie/persistent/users/jtenavid/e4nu_files/GENIE_Files/Splines/G18_10a_00_000/G18_10a_00_000_eFreeNucleon_Q2min_08_total_xsec.xml --config-dir /pnfs/genie/persistent/users/jtenavid/e4nu_files/e4nu-GENIE-config --probe-list 11 --vN-gen-list none --vA-gen-list none --e-ntotevents 10000000 --starting-point 4 --no-ghep-output --gst-output --tune G18_10a_00_000 --e-tgt-list 1000010010 --store-comitinfo --subjob-disk 4GB --subjob-memory 4GB --mainjob-memory 10GB --mainjob-disk 10GB --ebeam-energy 4.325 --git-location https://github.com/e4nu/Generator-Rad --git-branch jtv_radcorr --event-generator-list EMQEradcorr
```
