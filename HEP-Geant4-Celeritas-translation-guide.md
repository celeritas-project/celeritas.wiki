## Physics methods

### Discrete methods

The *Interactor* classes in Celeritas currently correspond to the `G4VEmModel::SampleSecondaries` method, used by `G4VEmProcess::PostStepDoIt`, in Geant4.

Celeritas    | Geant4       | GeantV
------------ | ------------ | ---------------
KleinNishinaInteractor | G4KleinNishinaCompton | KleinNishinaComptonModel

## Code constructs

Celeritas    | Geant4       | Notes
------------ | ------------ | ---------------
Interaction | G4VParticleChange | 
Secondary | *(none)* | Secondary is used to generate a new track
