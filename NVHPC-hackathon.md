# Systems

- [Server info](https://systems.nic.uoregon.edu/internal-wiki/index.php?title=Category:Servers)
- [Storage descriptions](https://systems.nic.uoregon.edu/internal-wiki/index.php?title=Service:storage)

# Environment

TODO: add to scripts/env/saturn.sh and add cmake presets

```
module load cmake nvhpc 
export PATH=/storage/users/s3j/spack/var/spack/environments/tools/.spack-env/view/bin:$PATH
source /home/users/s3j/spack/share/spack/setup-env.sh
spack env activate celeritas-nvhpc
```

# Setup

Config:
```yaml
config:
  install_tree:
    root: $spack/opt/spack
    projections:
      all: "{architecture}/{name}/{version}/{hash:7}"
  deprecated: true
  build_jobs: 26
```

Find externals:
```console
$ module load cmake cuda nvhpc
$ spack external find --scope=site
==> The following specs have been detected on this system and added to /storage/users/s3j/spack/etc/spack/packages.yaml
autoconf@2.69    bison@3.5.1   diffutils@3.7    gawk@5.0.1   groff@1.22.4   openssh@8.2p1      swig@4.0.1
automake@1.16.1  cmake@3.16.3  findutils@4.7.0  git@2.25.1   libtool@2.4.6  openssl@1.1.1f     tar@1.30
binutils@2.34    cmake@3.22.1  flex@2.6.4       gmake@4.2.1  m4@1.4.18      pkg-config@0.29.1  texinfo@6.7
$ spack compiler find --scope=site
==> Added 3 new compilers to /storage/users/s3j/spack/etc/spack/compilers.yaml
    nvhpc@22.5  gcc@11.1.0  gcc@9.4.0
==> Compilers are defined in the following files:
    /storage/users/s3j/spack/etc/spack/compilers.yaml
```

(also `module load llvm` and `spack external find llvm python`, and run `./scripts/dev/install-commit-hooks.sh`)

# Errors

## Geant4 build

Bad thread-local attributes:
```
"/tmp/s3j/spack-stage/spack-stage-geant4-11.0.2-7dcvmghd6n6rnnglmgvigabdhifmk2cs/spack-src/source/processes/electromagnetic/dna/management/include/G4Octree.icc", line 35: error: thread-local declaration follows non-thread-local declaration (declared at line 163 of "/tmp/s3j/spack-stage/spack-stage-geant4-11.0.2-7dcvmghd6n6rnnglmgvigabdhifmk2cs/spack-src/source/processes/electromagnetic/dna/management/include/G4Octree.hh")
  G4ThreadLocal G4Allocator<OCTREE>* OCTREE::fgAllocator = nullptr;
                                             ^

"/tmp/s3j/spack-stage/spack-stage-geant4-11.0.2-7dcvmghd6n6rnnglmgvigabdhifmk2cs/spack-src/source/processes/electromagnetic/dna/management/include/G4Octree.icc", line 35: error: thread-local storage class is not valid here
  G4ThreadLocal G4Allocator<OCTREE>* OCTREE::fgAllocator = nullptr;
```

Excessive recursion from a questionable hack to add "extensible enums":
```
"/tmp/s3j/spack-stage/spack-stage-geant4-11.0.2-7dcvmghd6n6rnnglmgvigabdhifmk2cs/spack-src/source/processes/electromagnetic/dna/management/include/G4CTCounter.hh", line 79: error: excessive recursion at instantiation of class "G4Number<191>"
  struct G4Number: public G4Number<N-1>{
                          ^
          detected during:
            instantiation of class "G4Number<N> [with N=192]" at line 79
            instantiation of class "G4Number<N> [with N=193]" at line 79
            instantiation of class "G4Number<N> [with N=194]" at line 79
            instantiation of class "G4Number<N> [with N=195]" at line 79
            instantiation of class "G4Number<N> [with N=196]" at line 79
            [ 54 instantiation contexts not shown ]
            instantiation of class "G4Number<N> [with N=251]" at line 79
            instantiation of class "G4Number<N> [with N=252]" at line 79
            instantiation of class "G4Number<N> [with N=253]" at line 79
            instantiation of class "G4Number<N> [with N=254]" at line 79
            instantiation of class "G4Number<N> [with N=255]" at line 79 of "/tmp/s3j/spack-stage/spack-stage-geant4-11.0.2-7dcvmghd6n6rnnglmgvigabdhifmk2cs/spack-src/source/processes/electromagnetic/dna/molecules/management/include/G4VMolecularDissociationDisplacer.hh"
```