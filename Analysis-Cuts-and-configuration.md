# (e,e'1p0π) 
## Analysis cuts overview
* Minimum electron momentum: 0.4 GeV/c (at 1.161 GeV), 0.55 GeV/c (at 2.216 GeV), 1.1 GeV/c (at 4.461 GeV).
* Minimum proton momentum: 0.3 GeV/c
* Minimum photon momentum: 0.3 GeV/c
* Minimum charged pion momentum: 0.15 GeV/c
* Minimum proton angle: 12 deg
* Minimum positive pion angle: 12 deg
* Minimum theta gamma: 8 deg
* Sectors 2 and 4 are not used
* Minimum Q2 cut: 0.1 GeV2/c2, 0.4 GeV2/c2, 0.8 GeV2/c2 at 1.161 GeV, 2.216 GeV and 4.461 GeV respectively.
* Maximum W cut: 2 GeV/c2
* Fiducial cuts
* Efficiency weights

## Configuration file

### Analysis cuts
```
UseAllSectors	        false
ApplyFiducial           true
ApplyAccWeights         true
ApplyReso               true
ApplyMomCut             true
ApplyMottWeight         true
ApplyOutEMomCut         true
ApplyQ2Cut	        true
ApplyWCut               true
ApplyPhiOpeningAngle	false
UsePhiThetaBand	        false
ApplyThetaSlice	        false
ApplyGoodSectorPhiSlice false
offset		        0
```

### Run configuration
```
IsData		        false
IsCLAS6Analysis         true
EBeam			_ENERGY_
TargetPdg		_TARGET_
NEvents		        _Number of events_
SubtractBkg             true
Toplogy 		11:1,2212:1,-211:0,221:0,22:0
MaxBackgroundMultiplicity 4
NRotations              1000
```

The user also has to specify the input and output files. See `example_configuration.txt`.

# (e,e'1p1π)
# Analysis cuts overview
* Minimum electron momentum: 0.4 GeV/c (at 1.161 GeV), 0.55 GeV/c (at 2.216 GeV), 1.1 GeV/c (at 4.461 GeV).
* Minimum proton momentum: 0.3 GeV/c
* Minimum photon momentum: 0.3 GeV/c
* Minimum charged pion momentum: 0.15 GeV/c
* Minimum proton angle: 12 deg
* Minimum positive pion angle: 12 deg
* Minimum theta gamma: 8 deg
* Sectors 2 and 4 are not used
* Minimum Q2 cut: 0.1 GeV2/c2, 0.4 GeV2/c2, 0.8 GeV2/c2 at 1.161 GeV, 2.216 GeV and 4.461 GeV respectively.
* Fiducial cuts
* Efficiency weights

# Configuration file

## Analysis cuts
```
UseAllSectors	        false
ApplyFiducial           true
ApplyAccWeights         true
ApplyReso               true
ApplyMomCut             true
ApplyMottWeight         true
ApplyOutEMomCut         true
ApplyQ2Cut	        true
ApplyWCut               false
ApplyPhiOpeningAngle	false
UsePhiThetaBand	        false
ApplyThetaSlice	        false
ApplyGoodSectorPhiSlice false
offset		        0
```

## Run configuration
```
IsData		        false
IsCLAS6Analysis         true
EBeam			_ENERGY_
TargetPdg		_TARGET_
NEvents		        _Number of events_
SubtractBkg             true
Toplogy 		11:1,2212:1,-211:1,221:0,22:0,111:0
MaxBackgroundMultiplicity 4
NRotations 1000
```
**NOTE**: The topology definition can be either `11:1,2212:1,-211:1,221:0,22:0,111:0` or `11:1,2212:1,-211:0,221:1,22:0,111:0`

The user also has to specify the input and output files. See `example_configuration.txt`.