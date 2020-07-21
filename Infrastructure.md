# Physics

## Structural motivations and definitions

All physics processes and all models have common data (energy limits, applicable particles) and operations (cross section calculations, finding applicable processes and models, applying cutoffs). Take advantage of this as much as possible (more shared operations -> higher track parallelism).

*Process*: (Insert good definition here)

*Model*: mathematical description of a process

Open question: how to relate discrete/continuous/decay processes. The layout below is with discrete processes in mind.

## Physics classes

Interactor: Encapsulates DoIt method of a process. Each of these will have to be hand-coded.
- Sample (or hardcode) number of secondaries
- Sample secondaries into SecondaryStack, return Interaction

PhysicsTableDef: storage for physics data
- Energy grid
- Value grid
- Interpolation method enum (e.g. linear, log, semilog-x, ...)
- Lookup acceleration option/data (e.g. known log-E grid)

PhysicsTableView: device lookup for physics data
- Take physics table def by reference
- Use interpolator classes to calculate values

ModelDef: storage for basic physics properties
- Applicable particle/energy range (?)
- Set of TableDef for the various cross section types

ProcessDef: simple attributes common to all processes
- Which particle(s?) it applies to (ParticleDefId particle_type)
- What energy range it applies to (lower, upper)
- What models it uses (??) (`span<ModelDefId>`: usually size one or two)
- `InteractorId` that corresponds to `Interactor` class for this process

PhysicsParams
- Manages all the different models, processes, physics tables for all the particles
- Map particle + energy -> applicable processes
- Has `DeviceVector<ProcessDef>`
- Owns `DeviceVector<ModelDef>`
- ... 
- `ProcessId` is the index of the process in the list
- `ModelId` for model

PhysicsState
- `MaterialId` for current state (initialize to invalid; compare to geometry state to determine whether cross sections/tables need to be recalculated)
- Cached cross sections (?)
- Next collision distance (or CPL) and corresponding `ProcessId`
- Flag (?) indicating the process Interactor successfully sampled secondaries

## Execution sequence

Kernel: update material and calculate interaction length
- Take MaterialTrackView (material ID) and compare against cached state material ID
- Update/invalidate cached cross sections for processes
- Sample distance-to-interaction for all processes, store distance and shortest
  ProcessId

Kernel(s): interact
- Reduction to find all ProcessIds that are being used
- Host-side virtual hierarchy, InteractorInterface abstract base class with a virtual function on host takes state vector and a "mask" for which ones apply to a process.
- Interactor dispatcher (maybe in PhysicsParams) loops over all processes that have at least one track that selected this process interaction
- Each virtual implementation launches a kernel asynchronously, masking so it calls Interactor only on applicable particles.
- Alternatively we hard-code an enum of Interactor objects and use LLVM-like RTTI to dispatch among them

Kernel: cutoffs
- Apply "production cuts" (kill secondaries produced by interaction as needed)