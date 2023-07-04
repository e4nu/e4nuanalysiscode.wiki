# Running splines - tips 
The following is common for all GENIE CMCs. 

The main complication when running splines is that EMRES on neutron and proton takes a very long time to be computed. This can be optimised by removing resonances on the calculation. If you want to keep all the resonances, it is recommended to first run the splines on free nucleons, and once it is computed, run the rest. Examples are given in the next section.

# Examples to run splines
## Free nucleon splines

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

Example:
```
python eAScatteringGridSubmitter.py --jobs-topdir <OUTPUT_DIR> --tune G18_10a_00_000 --total-xsec /pnfs/genie/scratch/users/jtenavid/MCGenerations/TestCarbonAdi/G18_10a_nuclei_Q2_def_total_xsec.xml --starting-point 4 --e-ntotevents 1000000 --nmaxevents 300000 --probe-list 11 --e-tgt-list 1000060120 --ebeam-energy 0.56 --no-ghep-output --gst-output --job-lifetime-generation 6 --job-memory-generation 3GB --job-disk-generation 3GB 
```


# Custom Q2 cut
You can use the scripts in `$GENIE/src/scripts/production/python`. There's a forked version of GENIE in the e4nu organization with the 0.4 or 0.8 Q2 minimum kinematic cut. Find an example as follows:

```
python eAScatteringGridSubmitter.py  --tune G18_10a_00_000 --git-location https://github.com/e4nu/Generator_Q08.git --jobs-topdir /pnfs/genie/scratch/users/jtenavid/MCGenerations/CLAS12Inclusive/Hydrogen/E6GeV/ --config-dir /pnfs/genie/scratch/users/jtenavid/DUNE/LarryFiles/config/  --probe-list 11 --e-tgt-list 1000010010,1000060120,1000010020,1000180400 --N-e-knots 50 --E-e-maxsplines 10 --stopping-point 4 --store-comitinfo
```

This will create the splines up to 10 GeV for H, D, C and Ar. 