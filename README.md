# LuxCoreDeps - The LuxCore Dependency Provider

## About

**LuxCoreDeps provides the dependencies required to build LuxCore, starting with
version 2.10.**

LuxCoreDeps is based on Conan dependency manager (https://conan.io/). It builds dependency
sets for the following 4 platforms:
- Linux
- Windows x86_64
- Windows ARM64
- MacOS ARM64

## How does it work?

### On provider side (LuxCoreDeps)
LuxCoreDeps populates a Conan cache, by building & installing all the
dependencies required to build LuxCore.
Dependencies encompass binaries, headers, build profiles, metadata...

Once populated, the cache is bundled (`conan cache save`) and published
in a Github release.

### On consumer side (LuxCore)
In LuxCore, the provided cache is downloaded from the LuxCoreDeps release
and restored locally (`conan cache restore`), thus making all the dependencies
available for LuxCore build.
In LuxCore, the download and restoration of the cache are wrapped in a convenient
`make deps` statement.

```mermaid
flowchart LR

  subgraph Deps ["`**LuxCoreDeps**`"]
  direction TB
  GetDeps("Get Dependency<br />Conan Recipes")
  --> BuildDeps(Build Dependencies<br /> in a Conan Cache)
  --> Save(Save Conan Cache)
  --> Publish("Publish Conan Cache<br />(Release)");
  end

  subgraph Core ["`**LuxCore**`"]
  direction TB
  Download("Download Conan Cache<br />(from LuxCoreDeps Release)")
  --> Restore(Restore Conan Cache)
  --> BuildLux(Build LuxCore<br />against Conan Cache);
  end

  Deps --> Core
```

### CPU instruction set variants

Linux x86_64 dependencies are available in two variants:

- `v3` (default): compiled with `-march=x86-64-v3` (AVX2, FMA, BMI1, BMI2;
  Haswell, 2013 and newer). This is the default and gives the best performance.
- `portable`: compiled with `-march=x86-64-v2` (SSE4.2/POPCNT, without
  AVX/AVX2/BMI/FMA) and with OpenVDB `simd=SSE42`. Use it for older CPUs such
  as Intel Ivy Bridge (e.g. Xeon E3-1280 V2), which would otherwise crash with
  `Illegal instruction` (SIGILL).

The variant is selected with the `LUX_CPU_VARIANT` environment variable
(`v3` or `portable`; unset or empty means `v3`). Any other value is rejected.
For the GitHub Actions workflows (`build.yml`, `release.yml`), use the
`cpu-variant` input: the default `v3` keeps the existing jobs, while
`portable` adds a Linux X86_64 portable build.

| Variant | Build artifact / release asset |
|---|---|
| `v3` (default) | `luxcore-deps-ubuntu-latest.zip` |
| `portable` | `luxcore-deps-ubuntu-latest-portable.zip` |

The portable variant requires rebuilding the dependencies themselves, not only
LuxCore: `-march` affects all Conan-built libraries (TBB, Embree, OpenVDB,
OIDN, OpenImageIO, ...). Conan and ccache caches are kept separate between
`v3` and `portable` so `v3` binaries can never leak into a portable build.
On modern CPUs the portable build is slower because AVX2/FMA/BMI instructions
are not used; this is an intentional compatibility trade-off. Portable is
currently supported on Linux x86_64 only (Windows and macOS builds remain
`v3`). Python wheels are not affected and keep their current baseline.



## Building & Publishing LuxCore Dependencies

_(For admin only - requires appropriate rights on repository)_

Dependencies are built from sources, thanks to Conan recipes. Building from
sources provides the following benefits:
- The binary compatibility (compiler version, GLIBC version etc.) can be controlled
  in a fine-grained manner. Which, in particular, is required for Python wheel.
- The options of each dependency can be selected precisely.
- The build options (SSE, AVX, compiler optimizations...) can also be selected
  in fine detail.
- Dependency source code can be debugged if needed, as deps can be compiled
  with debug information if needed (yes, dependencies sometimes contain bugs...)
- Dependency source code can be patched if needed.

LuxCoreDeps is exclusively intended to be run in continuous integration by
Github Actions. Other builds may exist, in local machines, but they should be
restricted to debugging.

To trigger dependency build & publish, use **LuxCore Dependency Releaser** action,
with `Run workflow` button:
https://github.com/LuxCoreRender/LuxCoreDeps/actions/workflows/release.yml. This
action will build the dependency package and publish it in a release. Please follow
semantic versioning when doing so.

Once built, dependencies are made available to LuxCore via LuxCoreDeps
**releases**: https://github.com/LuxCoreRender/LuxCoreDeps/releases

Note that, for debugging purpose, dependency build is also triggered by
`push` events; however, in that case, no release is created.



## Adding or Upgrading Dependencies in LuxCoreDeps

_(For admin only - requires appropriate rights on repository)_

Dependencies can be added or upgraded in LuxCoreDeps by upgrading the `conanfile.py`
file, located in the repository root.

Please refer to Conan documentation for syntax of `conanfile.py` and instructions
how to modify such a file.


## Tips & Caveats

### Where to start - LuxCoreDeps entry points
The main entry point is `.github/workflows/build.yml`.
Other interesting files may be:
- `run-conan.sh`: the bash script that invokes Conan
- `conanfile.py`: Conan script to build dependencies
- `conan-profiles`: folder with Conan profiles

### Versioning rules
LuxCoreDeps follows Semantic Versioning (https://semver.org).

### Compilation environment
For Python wheels to be built properly, it is essential that dependencies be built
by `CIBUILDWHEEL`, with the same environment (compiler version, manylinux container,
etc.) as the one intended for the wheels. This is especially true for Linux build, which
must occur in a manylinux container. See https://cibuildwheel.pypa.io/en/stable/ for more details.

### Local recipes
Most of Conan recipes used by LuxCoreDeps are to be found in Conan central repository (Conan center).
However, a few ones did not exist on-the-shelf and were created as local recipes: see `local-conan-recipes` folder.

### Debugging
Dependency build can be debugged locally using `nektos/act`
(https://github.com/nektos/act).

`utils/CI-local-build.sh` contains a working example of `act`invokation under Linux.

### More information
Some more information is available in LuxCore wiki:
- https://wiki.luxcorerender.org/Building_LuxCoreRender
- https://wiki.luxcorerender.org/Building_LuxCoreRender_-_FAQ

## License
This code is released under Apache 2.0 license.
