# Systems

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

(also `module load llvm` and `spack external find llvm`)