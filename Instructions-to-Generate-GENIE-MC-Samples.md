## Setup the GENIE enviroment
To run the GENIE files in the genie gpvms, you need an environmental variable setup to the Generator directory. 
1. In your software are: `git clone https://github.com/GENIE-MC/Generator.git;`
2. Create a `genie_env.sh` file containing the following and source it: 
```
#!/bin/bash

source /grid/fermiapp/products/larsoft/setups
setup root v6_12_06a -q e17:debug
setup lhapdf v5_9_1k -q e17:debug
setup log4cpp v1_1_3a -q e17:debug
setup pdfsets v5_9_1b

setup gdb v8_1
setup git v2_15_1
echo "Setting GENIE environment variables..."`

THIS_DIRECTORY="$( cd "$( dirname "${BASH_SOURCE[0]}" )" && pwd )"`
export GENIEBASE=$THIS_DIRECTORY
export GENIE=$GENIEBASE/Generator
export PYTHIA6=$PYTHIA_FQ_DIR/lib
export LHAPDF5_INC=$LHAPDF_INC
export LHAPDF5_LIB=$LHAPDF_LIB
export XSECSPLINEDIR=$GENIEBASE/data
export GENIE_REWEIGHT=$GENIEBASE/Reweight
export PATH=$GENIE/bin:$GENIE_REWEIGHT/bin:$PATH
export LD_LIBRARY_PATH=$GENIE/lib:$GENIE_REWEIGHT/lib:$LD_LIBRARY_PATH`

unset GENIEBASE
```

It is not necessary to install GENIE locally to run jobs on the grid. This steps give you access to GENIE scripts to submit jobs at the grid. The scripts live [here.](https://github.com/GENIE-MC/Generator/tree/master/src/scripts/production/python)

## Prepare input files
Create a directory in the `pnfs` are, either persistent or scratch. Store any required input file there (such as flux).

GENIE doesn't decay pi0 by default. This can be enabled by changing a GENIE configuration file. [CommonDecay.xml](https://github.com/GENIE-MC/Generator/blob/master/config/CommonDecay.xml). 
To use this file to configure GENIE in your jobs, simply create a `config` directory within your jobs directory and store the [CommonDecay.xml](https://github.com/GENIE-MC/Generator/blob/master/config/CommonDecay.xml) file in it. The following [line](https://github.com/GENIE-MC/Generator/blob/2735d7106e709e89567d91558380992022f8857c/config/CommonDecay.xml#L29) must be modified to enable pi0 decay: 
```
     <param type="bool" name="DecayParticleWithCode=111">   false </param>  <!--  pi^{0}            -->
```
Simply change the bool to `true`.

Your jobs directory should have the following format: 
- Your_jobs_DIR
  - config/ 
    - CommonDecay.xml 
    - other GENIE configuration files can be added here...
  - Input files for your jobs: flux.root

It is highly recommended to turn off all WARNING, INFO and similar messages off, and only report ERRORs. This avoids large output files that might cause your job to go on hold. To turn it off, add the `config/Messanger.xml` file to your config/ directory. Edit it so only ERRORS are reported. 

## Launch jobs

The script of interest for e4nu is [src/scripts/production/python/eAScatteringGridSubmitter.py](https://github.com/GENIE-MC/Generator/blob/master/src/scripts/production/python/eAScatteringGridSubmitter.py). To see the different options, simply do: 
`python eAScatteringGridSubmitter.py -h`. Additional instructions are provided in the GENIE READme.

Example to run e-C12 events with SUSAv2 and DUNE's flux: 
```
python eAScatteringGridSubmitter.py --jobs-topdir /pnfs/genie/scratch/users/jtenavid/DUNE/LarryFiles --total-xsec /pnfs/genie/persistent/users/jtenavid/Splines/GEM21_11a_00_000/master-routine_validation_01-xsec_vA/total_xsec.xml --config-dir /pnfs/genie/scratch/users/jtenavid/DUNE/LarryFiles/config/ --probe-list 11 --vN-gen-list none --vA-gen-list none --e-ntotevents 10000000 --flux /pnfs/genie/scratch/users/jtenavid/DUNE/LarryFiles/flux_dune_neutrino_ND.root,numu_flux --e-minenergy-fluxrange 1 --e-maxenergy-fluxrange 6 --starting-point 4 --no-ghep-output --gst-output --tune GEM21_11a_00_000 --e-tgt-list 1000060120 --store-comitinfo --subjob-disk 3GB --subjob-memory 3GB --mainjob-memory 10GB --mainjob-disk 10GB --submit-jobs
```

Notice `--config-dir` will configure GENIE to decay pi0 only when setting up the configuration dir to `config/CommonDecay.xml` and the corresponding flag is set to true.

## Targets of interest
- Hydrogen: `1000010010`
- Deuterium: `1000010020`
- Oxigen: `1000080160`
- Carbon: `1000060120`
- Argon: `1000200400`
- Calcium: `1000200480`

## CLAS6 Generations

### Energies of interest and Q2 cut 
* 1.161 GeV, 0.1 GeV2/c4
* 2.261 GeV, 0.4 GeV2/c4
* 4.461 GeV, 0.8 GeV2/c4

### Targets of interest
For now, 
- Carbon: `1000060120`

### Configuration of interest
Pi0 must be decayed using the instructions above. 