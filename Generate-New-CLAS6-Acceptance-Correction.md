# Introduction to concept - Main instructions
Acceptance correction are essential to correct for detector effects. In particular, for CLAS6, acceptance will correct for smearing effects, fiducial cuts, and efficiency. It will not correct for the kinematic cuts applied in the analysis. 

The acceptance correction is computed as the ratio between True Genie and True Reco. True GENIE is computed using GENIE events without detector effects (no smearing, fiducial cuts or efficiency weights). It does consider kinematic cuts (theta, momentum, Q2, W). All sectors are used. For the true reconstructed we use true signal events after momentum and theta cuts, with detector effects (efficiency, smearing and fiducials). In the following table you can find the summary of cuts applied in each case:
![image](https://github.com/e4nu/e4nuanalysiscode/assets/36236227/d6e267cf-f55e-401a-899c-8512ce8b5d09)

The acceptance correction factor is the ratio of the number of true signal events without detector effects to the number of true signal events with detector effects. The detector effects included momentum resolution, fiducial (acceptance) cuts and efficiency maps.
The fiducial cuts determine the useful areas of the detector as a function of particle momenta and angles, and the efficiency maps describe the efficiency of the detector as a function of particle momenta and angles. This factor corrects the effective electron
and proton solid angles to almost 4π. It excludes all electrons, pions and protons below their minimum angles


The easier way to compute the required input files for the acceptance calculation is the following:
1. Design the configuration file for your analysis. For instance: `https://github.com/e4nu/e4nuanalysiscode/blob/master/ConfFiles/example_configuration.txt`

2. Compute the True GENIE distribution. For this, you need these options:|
* IsData false
* **ComputeTrueAccCorr true**
* ComputeTrueRecoAccCorr false

3. Compute the True Reco GENIE distribution. For this, you need these options:|
* IsData false
* ComputeTrueAccCorr false
* **ComputeTrueRecoAccCorr true**

The `ComputeTrueAccCorr` and `ComputeTrueRecoAccCorr` will re-configure your analysis configuration to compute the true or true reco distribution. The output file (`*.root`) is automatically modified to `*_true.root` or `*truereco.root`.

# Available script to compute acceptance correction
There's a macro available to compute the acceptance given the analysis output files. The script lives in `PlottingScripts/compute_acceptance.C`.

## Input
The following inputs are required to run the script:
1. Analysis output file name. This corresponds to the analysed events file name (OutputFile in the configuration file). The `_true.root` file and `_truereco.root` files are not input requirements but must exist. 
2. Observable (<OBSERVABLE>) used for the acceptance calculation. The available observables are defined in the file. If your one is missing, simply add it to the script. 
3. Number of bins
4. Binning range
5. Optionally, you can specify if you want to compute the acceptance correction per sector. In such case, several files are created with the `*acceptance_correction_<OBSERVABLE>_sector_#.root` naming scheme. 

## Output
The acceptance correction is stored in `*acceptance_correction_<OBSERVABLE>.root`.

## Usage case
The acceptance correction is used to correct the data distributions from detector effects using the acceptance correction computed with MC data. In order to use it, 
1. Compute the data analysis using the ifarm files. The analysis configuration should be the same as for the MC, with the following exceptions:  `IsData true`, `InputFile <ifarm_path>/<filename>`
2. Acceptance correction and data must have the same binning. If you want to change the binning, you will have to re-compute the acceptance.
3. If the acceptance is computed for a given sector, the data distribution must also correspond to the same sector.
4. Simply scale the data by the acceptance correction in each bin.