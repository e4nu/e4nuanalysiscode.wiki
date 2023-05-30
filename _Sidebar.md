# Configuration Guide 

## Run configurables
- **EBeam**: beam energy. It should match the root file content
- **TargetPdg**: pdg of the target used in the run
- **NEvents**: number of events to run in your analysis
- **FirstEvent**: first event to start runing from. It can be used for parallelization

## Analysis topology definition
- **IsData**: used to inform the software whether the data is experimental (true) or not (false)
- **IsCLAS6Analysis**: bool set to true or false. For now it can only be true as CLAS12 is not available yet
- **Toplogy**: used to define the topology of the analysis. The format must be pdg1:multiplicity1,pdg2:multiplicity2 and so on

## Background subtraction method configurables
- **MaxBackgroundMultiplicity**: maximum background multiplicity to consider in your background substraction method
- **NRotations**: number of rotations used in the background substraction method
- **SubtractBkg**: bool. If true, the background substraction method is used. 

## AnalysisI cuts
All the following can be turned on/off by setting it to true/false 
- **ApplyPhiOpeningAngle**: see [line](https://github.com/e4nu/e4nuanalysiscode/blob/e1669032a67c265d7725fc78678ec6515b966580/src/analysis/AnalysisI.cxx#L68).
- **ApplyThetaSlice**: the limits for electron angle are defined [here](https://github.com/e4nu/e4nuanalysiscode/blob/e1669032a67c265d7725fc78678ec6515b966580/src/conf/AnalysisConstantsI.h#L24).
- **UseAllSectors**: if false, only some sectors are used, see [DetectorUtils](https://github.com/e4nu/e4nuanalysiscode/blob/e1669032a67c265d7725fc78678ec6515b966580/src/utils/DetectorUtils.cxx#L48) for more details.
- **ApplyFiducial**: used to turn off or on fiducials. Fiducials are used in the [MC analysis](https://github.com/e4nu/e4nuanalysiscode/blob/e1669032a67c265d7725fc78678ec6515b966580/src/analysis/MCCLAS6AnalysisI.cxx#L141) as well as the background subtraction method.
- **ApplyGoodSectorPhiSlice**: see [conf::GoodSectorPhiSlice(double phi)](https://github.com/e4nu/e4nuanalysiscode/blob/e1669032a67c265d7725fc78678ec6515b966580/src/conf/AnalysisCutsI.cxx#L42)
- **ApplyOutEMomCut**: the limits are defined [here](https://github.com/e4nu/e4nuanalysiscode/blob/e1669032a67c265d7725fc78678ec6515b966580/src/conf/AnalysisConstantsI.h#L15).
- **ApplyQ2Cut**: [cut on Q2](https://github.com/e4nu/e4nuanalysiscode/blob/e1669032a67c265d7725fc78678ec6515b966580/src/conf/AnalysisCutsI.cxx#L52) which depends on the beam energy. 
- **ApplyWCut**: [cut on W](https://github.com/e4nu/e4nuanalysiscode/blob/e1669032a67c265d7725fc78678ec6515b966580/src/conf/AnalysisCutsI.cxx#L67).
- **ApplyMomCut**: it considers a minimum momentum cut for hadrons. The cut depends on the pdg of the hadron and the beam energy. You can find the exact values [here](https://github.com/e4nu/e4nuanalysiscode/blob/e1669032a67c265d7725fc78678ec6515b966580/src/conf/AnalysisCutsI.cxx#L13), and it's [implementation](https://github.com/e4nu/e4nuanalysiscode/blob/882df6efff649773bdd17b25726fa962058b0141/src/analysis/AnalysisI.cxx#L121).

## MCCLAS6AnalysisI Cuts

All the following can be turned on/off by setting it to true/false 

- **ApplyAccWeights**: used to consider efficiency maps. The maps location is `$E4NUANALYSIS/data/AcceptanceMaps/CLAS6/`. They depend on the beam energy, target and hadron pdg (see [AccpetanceMapsI](https://github.com/e4nu/e4nuanalysiscode/blob/e1669032a67c265d7725fc78678ec6515b966580/src/conf/AccpetanceMapsI.cxx#L14)). It is implemented in [MCCLAS6AnalysisI](https://github.com/e4nu/e4nuanalysiscode/blob/e1669032a67c265d7725fc78678ec6515b966580/src/analysis/MCCLAS6AnalysisI.cxx#L175).
- **ApplyReso**: used to smear the particles momentum. It only depends on the hadron pdg. You can find the values used [here](https://github.com/e4nu/e4nuanalysiscode/blob/e1669032a67c265d7725fc78678ec6515b966580/src/conf/ParticleI.h#L31). See the implementation [here](https://github.com/e4nu/e4nuanalysiscode/blob/e1669032a67c265d7725fc78678ec6515b966580/src/analysis/MCCLAS6AnalysisI.cxx#L198).
- **ApplyMottWeight**: it scales the events by the [Mott Scaling](https://github.com/e4nu/e4nuanalysiscode/blob/e1669032a67c265d7725fc78678ec6515b966580/src/physics/MCEvent.cxx#L38) to correct for the different coupling

It is also possible to change the configuration to use GENIE information before FSI effects. To do so, simply do:
- **No FSI** true

To use only true signal events, 
- **TrueSignal** true 

## Histogram configurables
- **RangeList**: min1:max1,min2:max2,..,minN:maxN
- **ObservableList**: obs1,obs2,...,obsN
- **NBinsList**: nb1,nb2,...,nbN
- **NormalizeHists**: set to true to normalize from event distribution to cross section
- **DebugBkg**: add background plots for debugging

You can find the available observables [here](https://github.com/e4nu/e4nuanalysiscode/blob/e029793c6e445fe2179e42a30e3c55eeaf1af980/src/physics/EventI.cxx#L149)

## Input and output files configurables
- **InputFile**: path to input root files with events to analize
- **OutputFile**: output root files with analised events and histograms
- **XSecFile**: path to xml file for MC normalization

## Acceptance Correction

We compute the acceptance correction (acc corr = 1/efficiency), as : 

Acceptance Correction = True Signal Events / True Reconstructed Signal Events 

The corresponding files can be obtained with the same configuration files, with an additional option:
- **ComputeTrueAccCorr**: if true, it computes the true signal spectra for the configuration of interest. It is used for the acceptance correction calculation.
- **ComputeTrueRecoAccCorr**: if true, it also computes the true reconstructed signal spectra for the configuration of interest. It is used for the acceptance correction calculation.