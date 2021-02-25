- Returning early from interact kernels *before* constructing thread views (@pcanal)
- Pulling RNG state into local memory in RNGEngine constructor, then writing back to global memory in the RNGEngine destructor
- Rearrange memory layout of data to have more struct-of-array accesses (e.g. have `MaterialTrackView::element_scratch` aligned and strided by number of tracks and padded, change particle data to have energy and def_id as separate contiguous arrays)
- Possibly allow inter-thread cooperation, refactoring track views and such so that they have null-ops for inactivate threads (except when being cooperative with other threads) rather than just returning early
- For EM cross sections: instead of splitting the energy range into a regular scaling and a 1/E scaling, store the actual cross section values and just change the interpolation from special-casing 1/E to using log/semilog interpolation.
- For models like positron annihilation->two gammas, photoelectric scattering, and Moller-Bhabha — where a substantial part of the kernel is completely different — break the `if` blocks (if at rest, if electron vs positron, if xrays are enabled) into separate helper classes that can serve as template arguments for the interactors. Then try instantiating the interactors on the different templates to see how that affects kernel size/register usage. Then try splitting into multiple model IDs.

Reviewing the CUDA best practices guide hints at a few other potentials:
- Use signed integers for indexing, rather than unsigned, so the compiler doesn't have to worry about overflow
- Instead of sampling on `[0, 2pi)`, provide a function/functor that does the rotate-from-spherical by sampling on `[0, 2)` and using the special `sinpi` and `cospi` functions.