You can use the scripts in `$GENIE/src/scripts/production/python`. There's a forked version of GENIE in the e4nu organization with the 0.4 or 0.8 Q2 minimum kinematic cut. Find an example as follows:

```
python eAScatteringGridSubmitter.py  --tune G18_10a_00_000 --git-location https://github.com/e4nu/Generator_Q08.git --jobs-topdir /pnfs/genie/scratch/users/jtenavid/MCGenerations/CLAS12Inclusive/Hydrogen/E6GeV/ --config-dir /pnfs/genie/scratch/users/jtenavid/DUNE/LarryFiles/config/  --probe-list 11 --e-tgt-list 1000010010,1000060120,1000010020,1000180400 --N-e-knots 50 --E-e-maxsplines 10 --stopping-point 4 --store-comitinfo
```

This will create the splines up to 10 GeV for H, D, C and Ar. 