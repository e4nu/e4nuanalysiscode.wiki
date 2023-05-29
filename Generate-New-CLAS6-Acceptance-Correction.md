Acceptance correction are essential to correct for detector effects. In particular, for CLAS6, acceptance will correct for smearing effects, fiducial cuts, and efficiency. It will not correct for the kinematic cuts applied in the analysis. 

The acceptance correction is computed as the ratio between True Genie and True Reco. True GENIE is computed using GENIE events without detector effects (no smearing, fiducial cuts or efficiency weights). It does consider kinematic cuts (theta, momentum, Q2, W). All sectors are used. For the true reconstructed we use true signal events after momentum and theta cuts, with detector effects (efficiency, smearing and fiducials). In the following table you can find the summary of cuts applied in each case:
![image](https://github.com/e4nu/e4nuanalysiscode/assets/36236227/d6e267cf-f55e-401a-899c-8512ce8b5d09)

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