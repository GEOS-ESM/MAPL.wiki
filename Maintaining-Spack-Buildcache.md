This page details the efforts to create a buildcache for use in Spack CI tests
in MAPL.

## Useful Links

- [Spack Buildcache Documentation](https://spack.readthedocs.io/en/latest/binary_caches.html)
- [setup-spack GitHub Action](https://github.com/spack/setup-spack)
- [Possible Example](https://github.com/FluidNumerics/SELF/blob/main/.github/workflows/linux-gnu-cmake.yml)

## Building Packages on AWS

### Preliminaries

#### Padded Length

Testing showed we apparently need to increase the length of the padding in the
install tree. This is what I ran:
```
spack config add config:install_tree:padded_length:256
```

> **Note:** `padded_length: 256` is now **strictly required** for relocating buildcache binaries onto CI runners after Spack removed `patchelf` longer-prefix relocation (`spack/spack#53423`). On Spack ≥ 1.3 (`spack/spack#52468`), user-scope config files (`config.yaml`, `toolchains.yaml`, `packages.yaml`, `repos.yaml`) live in `~/.config/spack/` rather than `~/.spack/`.

#### Installing GCC 15

I need to move the build cache to gcc 15. So I need to install it on ubuntu:

```
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt update
sudo apt install gcc-15 g++-15 gfortran-15 -y
```

#### toolchains.yaml

I have a `toolchains.yaml` that looks like this:

```yaml
toolchains:
  gcc-gfortran-14:
  - spec: "%c=gcc@14.3.0"
    when: "%c"
  - spec: "%cxx=gcc@14.3.0"
    when: "%cxx"
  - spec: "%fortran=gcc@14.3.0"
    when: "%fortran"
  gcc-gfortran-15:
  - spec: "%c=gcc@15.2.0"
    when: "%c"
  - spec: "%cxx=gcc@15.2.0"
    when: "%cxx"
  - spec: "%fortran=gcc@15.2.0"
    when: "%fortran"
```

#### packages.yaml

My current `packages.yaml` is set as:

```yaml
packages:

  gcc:
    externals:
    - spec: gcc@13.3.0 languages='c,c++,fortran'
      prefix: /usr
      extra_attributes:
        compilers:
          c: /usr/bin/gcc
          cxx: /usr/bin/g++
          fortran: /usr/bin/gfortran
        flags: {}
        environment: {}
        extra_rpaths: []
    - spec: gcc@14.2.0 languages='c,c++,fortran'
      prefix: /usr
      extra_attributes:
        compilers:
          c: /usr/bin/gcc-14
          cxx: /usr/bin/g++-14
          fortran: /usr/bin/gfortran-14
        flags: {}
        environment: {}
        extra_rpaths: []
    - spec: gcc@15.2.0 languages='c,c++,fortran'
      prefix: /usr
      extra_attributes:
        compilers:
          c: /usr/bin/gcc-15
          cxx: /usr/bin/g++-15
          fortran: /usr/bin/gfortran-15
    buildable: false

  all:
    require: target=x86_64_v3
    providers:
      mpi: [openmpi, intel-oneapi-mpi]
      blas: [openblas, intel-oneapi-mkl]
      lapack: [openblas, intel-oneapi-mkl]

  openmpi:
    require:
    - any_of: ['%gcc']
      message: Only use Open MPI with GCC

  intel-oneapi-mpi:
    require:
    - any_of: ['%oneapi']
      message: Only use Intel MPI with Intel

  hdf5:
    variants: +fortran +szip +hl +threadsafe +mpi
    # Note that cdo requires threadsafe, but hdf5 doesn't
    # seem to want that with parallel. Hmm.
  netcdf-c:
    variants: +dap
  esmf:
    variants: ~pnetcdf ~xerces
  cdo:
    variants: ~proj ~fftw3
    # cdo wanted a lot of extra stuff for proj and fftw3. Turn off for now
  pflogger:
    variants: +mpi
  pfunit:
    variants: +mpi +fhamcrest
  fms:
    require: '@2024.03 ~gfs_phys +pic constants=GEOS precision=32,64 +deprecated_io ~yaml target=x86_64_v3'
    # NOTE: I have to re-add the target here otherwise spack seemed to not build for a generic processor
  mapl:
    variants: +extdata2g +fargparse +pflogger +pfunit ~pnetcdf
```

#### repos.yaml

Spack is now split with packages in a separate repo. To be consistent, we manually
clone and put it in a place easy to maintain. As such, our `repos.yaml` is:

```yaml
repos:
  builtin:
    git: git@github.com:spack/spack-packages.git
    destination: /home/ubuntu/spack-packages
  geosesm: /home/ubuntu/geosesm-spack
```

### Building the Buildcache (ESMF 9, GCC 15)

#### ESMF 9

There is now a need to have ESMF 9 in a buildcache. But, testing shows that you
can't really have two versions of ESMF in the same Spack environment. You should, but
the fact that ESMF v9.0.0b18 is not a "real" release but a git commit makes it tricky.

So, let's make a *new* Spack environment and buildcache just for ESMF 9.

First, I did `spack edit esmf` and added the 9.0.0b11 version to the package.py file (see below).

```diff
diff --git a/repos/spack_repo/builtin/packages/esmf/package.py b/repos/spack_repo/builtin/packages/esmf/package.py
index 295f2c42de..1b20392bdc 100644
--- a/repos/spack_repo/builtin/packages/esmf/package.py
+++ b/repos/spack_repo/builtin/packages/esmf/package.py
@@ -33,6 +33,7 @@ class Esmf(MakefilePackage, PythonExtension):
     # Develop is a special name for spack and is always considered the newest version
     version("develop", branch="develop")
     # generate chksum with 'spack checksum esmf x.y.z'
+    version("9.0.0b18", commit="c12f7f42f7c6e95ede1a19c0b596f36d714620c3")
     version("8.9.1", sha256="e3fafd0c057bf1c3b4c41c997b392016d621b1f1a7c601355c325a7f58425d78")
     version("8.9.0", sha256="586e0101d76ff9842d9ad43567fae50317ee794d80293430d9f1847dec0eefa5")
     version("8.8.1", sha256="b0acb59d4f000bfbdfddc121a24819bd2a50997c7b257b0db2ceb96f3111b173")
```

> [!IMPORTANT]
> **Spack XDG Layout Transition Reminder (one-time when pulling Spack past `0f598ff5ee` / #52468)**
>
> Before creating a new buildcache after updating Spack `develop` on AWS:
> 1. **User config moved to `~/.config/spack/`:** On your first `spack` run after pulling, Spack auto-copies `~/.spack/*.yaml` to `~/.config/spack/`. Make any future config edits in **`~/.config/spack/`** (if `~/.spack` is a git repo, move it to `~/.config/spack`—see [migration notes](https://gist.github.com/mathomp4/942521ea76dd13119e6f4a312be4d0d5)).
> 2. **Environment migration prompt:** Spack will ask interactively whether to move existing environments from `$spack/var/spack/environments` to `~/.local/share/spack/environments` (either `y` or `n` is fine; existing installs stay in `$spack/opt/spack` via `$spack/etc/spack/layout/config.yaml`).
> 3. **Verify `padded_length: 256`:** Run `spack config get config` and confirm `install_tree.padded_length: 256` is still active (`patchelf` longer-prefix relocation was removed in `spack/spack#53423`, so padding is mandatory).
> 4. **Clean up `~/.spack` once verified:** Run `spack migrate cleanup-old --dry-run` and then `spack migrate cleanup-old` so you don't accidentally edit stale files in `~/.spack/`.

#### Create Spack Environment - FMS2024

It turns out, you can't build or push a buildcache unless you are in a Spack environment. So we need to create one:

```
spack env create geos-buildcache-esmf9-gcc15-fms2024
spack env activate -p geos-buildcache-esmf9-gcc15-fms2024
```

#### Add Packages to Environment - FMS2024

```
spack spec geosgcm-deps@11.10.2 %gcc-gfortran-15 ^esmf@9.0.0b18
```

Check to make sure that has the right ESMF and FMS version. Then:

```
spack add geosgcm-deps@11.10.2 %gcc-gfortran-15 ^esmf@9.0.0b18
spack install geosgcm-deps@11.10.2 %gcc-gfortran-15 ^esmf@9.0.0b18
```

#### Add mirror for buildcache - FMS2024

```
spack mirror add --oci-username mathomp4 --oci-password-variable GEOS_BUILDCACHE_TOKEN --unsigned geos-buildcache oci://ghcr.io/GEOS-ESM/geos-buildcache-esmf9-gcc15-fms2024
```

#### Pushing the Buildcache - FMS2024

```
spack buildcache push --update-index oci://ghcr.io/GEOS-ESM/geos-buildcache-esmf9-gcc15-fms2024
```

#### Deactivating Spack Environment - FMS2024

```
spack env deactivate
```

#### Create Spack Environment - FMS2026

It turns out, you can't build or push a buildcache unless you are in a Spack environment. So we need to create one:

```
spack env create geos-buildcache-esmf9-gcc15-fms2026
spack env activate -p geos-buildcache-esmf9-gcc15-fms2026
```

#### Add Packages to Environment - FMS2026

```
spack spec geosgcm-deps@12.1.0 %gcc-gfortran-15 ^esmf@9.0.0b18
```

Check to make sure that has the right ESMF and FMS version. Then:

```
spack add geosgcm-deps@12.1.0 %gcc-gfortran-15 ^esmf@9.0.0b18
spack install geosgcm-deps@12.1.0 %gcc-gfortran-15 ^esmf@9.0.0b18
```

#### Add mirror for buildcache - FMS2026

```
spack mirror add --oci-username mathomp4 --oci-password-variable GEOS_BUILDCACHE_TOKEN --unsigned geos-buildcache oci://ghcr.io/GEOS-ESM/geos-buildcache-esmf9-gcc15-fms2026
```

#### Pushing the Buildcache - FMS2026

```
spack buildcache push --update-index oci://ghcr.io/GEOS-ESM/geos-buildcache-esmf9-gcc15-fms2026
```


### Pinning Spack in CI

Package hashes depend on the exact Spack and spack-packages commits, so CI must
use the same ones the buildcache was built with. After (re)building the
buildcache, record both commits on the build machine:

```
git -C $(spack location -r) rev-parse HEAD   # Spack core
git -C $(spack location -P) rev-parse HEAD   # spack-packages
```

Then update the defaults in `spack_gcc_build.yml` in the CI-workflows repo:

- `spack-ref` <- Spack core commit
- `spack-packages-ref` <- spack-packages commit
