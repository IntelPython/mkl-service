# changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [dev] (MM/DD/YYYY)

### Added
* The regular (GIL-enabled) wheels for Python 3.12 and newer are now a single `cp312-abi3` wheel, built against the Python Limited API 3.12; the Python 3.11 and free-threaded wheels stay version-specific, as do the conda packages and builds from source [gh-279](https://github.com/IntelPython/mkl-service/pull/279)

### Changed
* `pyproject.toml` declares `LICENSE.txt` in `license-files`, and the minimum `meson-python` is now 0.18.0, the first version that supports `license-files` [gh-276](https://github.com/IntelPython/mkl-service/pull/276)

### Fixed

## [2.9.0] (10/02/2026)

### Added
* Enabled support of Python 3.15 [gh-243](https://github.com/IntelPython/mkl-service/pull/243)
* Added support for free-threaded (GIL-disabled) CPython builds: the Cython extension is compiled with `freethreading_compatible=True` and `_mklinit` declares `Py_MOD_GIL_NOT_USED`, so importing `mkl` no longer re-enables the GIL [gh-213](https://github.com/IntelPython/mkl-service/pull/213)
* Added support for new build option `ilp64` to initialize MKL with the ILP64 interface, which also resolves some build warnings [gh-184](https://github.com/IntelPython/mkl-service/pull/184)
* Exposed `mkl_malloc` and related MKL calls to Python via `MKLMemory` class which supports the Python buffer protocol [gh-182](https://github.com/IntelPython/mkl-service/pull/182)

### Changed
* Raised the minimum build-time `Cython` requirement to `3.1.0`, the first release providing the `freethreading_compatible` directive [gh-213](https://github.com/IntelPython/mkl-service/pull/213)
* Building from source now requires a C11-atomics-capable compiler (on Windows, Visual Studio 2022 17.5 or newer), used by the new `MKLMemory` extension [gh-182](https://github.com/IntelPython/mkl-service/pull/182)

### Removed
* Removed the `python-gil` constraint from the conda recipes, which pinned `mkl-service` to GIL-enabled Python 3.14 builds [gh-213](https://github.com/IntelPython/mkl-service/pull/213)
* Removed the `IS_PY3K` macro and the dead Python 2 module-init branch from `_mklinitmodule.c`, since the project requires Python 3.10+ [gh-235](https://github.com/IntelPython/mkl-service/pull/235)

## [2.8.0] (07/23/2026)

### Changed
* Migrated the build system from `setuptools` to `meson-python`, removing `setup.py` in favor of `meson.build` [gh-174](https://github.com/IntelPython/mkl-service/pull/174)

### Fixed
* Emit one `-rpath` linker argument per path instead of colon-joining them, so the runtime library search path is baked correctly into macOS (Mach-O) extensions [gh-222](https://github.com/IntelPython/mkl-service/pull/222)

## [2.7.2] (05/11/2026)

### Fixed
* Fixed `pip check` for environments installing `mkl-service` [gh-201](https://github.com/IntelPython/mkl-service/pull/201), broken when `mkl` was introduced as runtime dependency [gh-177](https://github.com/IntelPython/mkl-service/pull/177)

## [2.7.1] (05/08/2026)

### Changed
* Make `mkl-service` backward compatibility from MKL 2026.0 down to at least 2023.2 [gh-193](https://github.com/IntelPython/mkl-service/pull/193), broken by [gh-175](https://github.com/IntelPython/mkl-service/pull/175)

### Fixed
* Changed insecure HTTP URLs to HTTPS in `pyproject.toml` and conda recipe files for improved security [gh-189](https://github.com/IntelPython/mkl-service/pull/189)

## [2.7.0] (04/16/2026)

### Added
* Added support for ISA constants `"avx10"` and `"avx512_e5"` and CNR constants `"avx10"` and `"avx10,strict"` [gh-175](https://github.com/IntelPython/mkl-service/pull/175)

### Changed
* Added `mkl` as a runtime dependency and `mkl-devel` as build dependency in `pyproject.toml` [gh-177](https://github.com/IntelPython/mkl-service/pull/177)

### Removed
* Dropped support for Python 3.9 [gh-118](https://github.com/IntelPython/mkl-service/pull/118)
* Dropped support for `"ssse3"`, `"sse4_1"`, `"avx"`, `"avx512_mic"`, `"avx512_mic,strict"`, and `"avx512_mic_e1"` cbwr branches [gh-173](https://github.com/IntelPython/mkl-service/pull/173)

### Fixed
* Fixed Cython warnings when building `mkl-service` [gh-183](https://github.com/IntelPython/mkl-service/pull/183)
* Removed use of star import in `mkl-service` initialization, which removes imported module pollution from the namespace [gh-178](https://github.com/IntelPython/mkl-service/pull/178)

## [2.6.1] (11/25/2025)

### Fixed
* Fixed the run-time dependencies of `mkl-service` package to explicitly depend on a non–free-threaded (GIL-enabled) Python [gh-111](https://github.com/IntelPython/mkl-service/pull/111)

## [2.6.0] (10/06/2025)

### Added
* Enabled support of Python 3.14 [gh-100](https://github.com/IntelPython/mkl-service/pull/100)

### Changed
* Used `GIT_DESCRIBE_TAG` and `GIT_DESCRIBE_NUMBER` in `meta.yaml` instead of manually stepping the numbers [gh-98](https://github.com/IntelPython/mkl-service/pull/98)

## [2.5.2] (07/01/2025)

### Fixed
* Updated `meta.yaml` with proper license description to pass the validation rules [gh-87](github.com/IntelPython/mkl-service/pull/87)

## [2.5.1] (06/27/2025)

### Fixed
* Resolved import issue in the virtual environment which broke loading of MKL libs [gh-85](github.com/IntelPython/mkl-service/pull/85)

## [2.5.0] (06/03/2025)

### Added
* Added support for python 3.13 [gh-72](github.com/IntelPython/mkl-service/pull/72)
* Added support in virtual environment out of the box [gh-79](github.com/IntelPython/mkl-service/pull/79)

### Changed
* Migrated from `setup.py` to `pyproject.toml` [gh-66](github.com/IntelPython/mkl-service/pull/66)

## [2.4.2] (10/12/2024)

Tests checking library version moved to the end of the test suite, as after it is run, the state of the library is finalized, and tests that modify that state may fail.

Updated installation instructions.

## [2.4.1]

Transition from `nose` to `unittest` and then to `pytest` to enable support for Python 3.12.

Added Github Actions CI.

Removed `six` as a dependency.

## [2.4.0.post1]

Update description for PyPI package installation

## [2.4.0]

Fixed issue [#14](https://github.com/IntelPython/mkl-service/issues/14).

Added [`mkl.set_num_stripes`](https://software.intel.com/content/www/us/en/develop/documentation/onemkl-developer-reference-c/top/support-functions/threading-control/mkl-set-num-stripes.html) and [`mkl.get_num_stripes`](https://software.intel.com/content/www/us/en/develop/documentation/onemkl-developer-reference-c/top/support-functions/threading-control/mkl-get-num-stripes.html)

Also expanded support `isa` keyword argument values in `mkl.enable_instructions(isa=isa)` function per recent [Intel® oneAPI Math Kernel Library (oneMKL)](https://www.intel.com/content/www/us/en/docs/onemkl/developer-guide-linux/2025-2/instruction-set-specific-dispatch-on-intel-archs.html) support.

## [2.3.0]

Fixed CI to actually execute tests. Populated CBWR constants to match MKL headers.

Added tests checking that `cbwr_set` and `cbwr_get` round-trip.

## [2.2.0]

Closed issues #8, #7 and #5.

Extended `mkl.cbwr_set` to recognize `'avx512_e1'`, `'avx512_mic_e1'`, as as strict conditional numerical reproducibility, supported via `'avx2,strict'`, `'avx512,strict'` (see [issue/8](http://github.com/IntelPython/mkl-service/issues/8)).

Extended `mkl.cbwrt_get()` to mean `mkl.cbwr('all')`.

## [2.1.0]

Change in setup script to not use `numpy.distutils` thus removing numpy as build-time dependency.

Change in conda-recipe to allow conda build to build the recipe, but ignoring run export on mkl-service coming from mkl-devel metadata.

## [2.0.2]

Correction to `setup.py` to not require Cython at the installation time.

## [2.0.1]

Re-release, with some changes necessary for public CI builds to work.

## [2.0.0]

Work-around for VS 9.0 not having `inline` keyword, allowing the package to build on Windows for Python 2.7

## [2.0.0]

Rerelease of `mkl-service` package with version bumped to 2.0.0 to avoid version clash with `mkl-service` package from Anaconda.

Improved argument checking, which raises an informative error.

Loading the package with `import mkl` initializes Intel(R) MKL library to use LP64 interface (i.e. use of environment variable `MKL_INTERFACE` will not have effect).

The choice of threading layer can be controlled with environment variable `MKL_THREADING_LAYER`. However the unset variable is interpreted differently that in Intel(R) MKL itself. If `mkl-service` detects that Gnu OpenMP has been loaded in Python space, the threading layer of Intle(R) MKL will be set to Gnu OpenMP, instead of Intel(R) OpenMP.

## [1.0.0]

Initial release of `mkl-service` package.
