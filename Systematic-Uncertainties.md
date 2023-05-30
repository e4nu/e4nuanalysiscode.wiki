# Systematic Uncertanties 
In the [e4nu Nature Paper](https://www.nature.com/articles/s41586-021-04046-5) considered several major sources of systematic uncertainties:

1. Angular dependence of the pion-production cross-section (for the undetected-pion subtraction)
2. Effects of fiducial cuts on undetected particle subtraction
3. Photon identification cuts
4. The sector-to-sector variation of the data to e-GENIE ratio
5. The model dependence of the acceptance correction
6. Uncertainties in the normalization measurement

## Angular dependence of the pion-production cross-section (for the undetected-pion subtraction)

When we rotated events containing pions around the momentum transfer vector, we assumed that the cross-section did not depend on ϕ. We tested the ϕ independence of the pion-production cross-section by weighting the subtraction using the measured ϕ-dependent H(e, e′pπ) cross-sections of [PhysRevC.101.015208](https://journals.aps.org/prc/pdf/10.1103/PhysRevC.101.015208). This changed the subtracted spectra by about 1% and was included as a systematic uncertainty. 

## Effects of fiducial cuts on undetected particle subtraction

The subtraction of events with undetected pions depends on the CLAS acceptance for such particles. The final spectrum should be independent of the CLAS pion acceptance. We estimated the effect of varying the CLAS acceptance on the undetected particle subtraction by comparing the results using the nominal fiducial cuts and using fiducial cuts with the ϕ acceptance in each CLAS sector reduced by 6° or about 10–20%. This changed the resulting subtracted spectra by about 1% at 1.159 and 2.257 GeV and by 4% at 4.453 GeV. This difference was included as a point-to-point systematic uncertainty.

## Photon identification cuts

We also varied the photon identification cuts. We identified photons as neutral particle hits in the calorimeter with a velocity greater than two standard deviations (3σ at 1.159 GeV) below the mean of the photon velocity peak (at v = c). We varied this limit by ±0.25σ. This gave an uncertainty in the resulting subtracted spectra of 0.1%, 0.5% and 2% at
1.159, 2.257 and 4.453 GeV, respectively.

## The sector-to-sector variation of the data to e-GENIE ratio

CLAS has six almost-identical sectors:
![image](https://github.com/e4nu/e4nuanalysiscode/assets/36236227/ae1e2756-b625-4b54-9905-bd6437e1da08)

The primary difference among the sectors is the distribution of dead detector channels. We attempted to account for these dead channels in our fiducial cuts (where we cut away dead or partially dead regions of the detector) and in our acceptance maps, where we measured the effect of the dead detectors on the particle detection efficiency and applied that efficiency to the particles generated in the e-GENIE Monte Carlo simulation. If our fiducial cuts and acceptance maps completely accounted for the effect of the dead and inefficient detector channels, then the ratio of data to e-GENIE should be the same for all six sectors. We discarded sectors with anomalous data to e-GENIE ratios and used the variance of the ratios for the remaining sectors as a measure of the uncertainty in the measured normalized yields. This gave a point-to-point systematic uncertainty of 6%.

## The model dependence of the acceptance correction

We calculated the acceptance correction factors using both G2018 and SuSAv2. We shifted the G2018 results so that the energy reconstruction peaks lined up at the correct beam energy. We used the bin-by-bin average of the two correction factors as the acceptance correction factor and the bin-by-bin difference divided by 12 as the uncertainty. We averaged the uncertainty over the entire peak to avoid large uncertainties due to small misalignments. 

![image](https://github.com/e4nu/e4nuanalysiscode/assets/36236227/f0019670-a4c7-4e6b-bf38-8fd93d8afedf)

## Uncertainties in the normalization measurement

The overall normalization was determined using inclusive 4.4-GeV H(e, e′) measurements. The measured and simulated H(e, e′) cross-sections agreed to within an uncertainty of 3%, which we use as a normalization uncertainty.
