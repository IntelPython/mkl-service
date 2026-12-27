# AGENTS.md

Entry point for agent context in this repo.

## What this repository is
`mkl-service` provides a Python API for runtime control of Intel® oneMKL (Math Kernel Library). It exposes support functions for:
- Threading control (set/get number of threads, domain-specific threading)
- Version information (MKL version, build info)
- Memory management (peak memory usage, memory statistics)
- Aligned memory allocation (`MKLMemory`, a buffer-protocol object backed by `mkl_malloc`)
- Conditional Numerical Reproducibility (CNR)
- Timing functions (get CPU/wall clock time)
- Miscellaneous utilities (MKL_VERBOSE control, etc.)

Originally part of Intel® Distribution for Python*, now a standalone package available via conda-forge and Intel channels.

## Key components
- **Python interface:** `mkl/__init__.py` — public API surface
- **Cython wrapper:** `mkl/_py_mkl_service.pyx` — wraps MKL support functions
- **Cython allocator:** `mkl/_mkl_memory.pyx` — `MKLMemory`, wraps `mkl_malloc`/`mkl_calloc`/`mkl_realloc`/`mkl_free`
- **C init module:** `mkl/_mklinitmodule.c` — Linux-side MKL runtime preloading / initialization
- **Helper:** `mkl/_init_helper.py` — Windows venv DLL loading helper
- **Build system:** meson-python + Cython
- **Intel CI:** `ci/`, `.github/workflows/intel-ci.yml`; see `ci/README.md`

## Build dependencies
**Required:**
- Intel® oneMKL
- meson-python
- CMake
- Ninja
- Cython 3.1+ (required for the `freethreading_compatible` directive)
- Python 3.10+

**Build against an existing `mkl` installation:**

Install the build dependencies via Conda:
```bash
conda install -c conda-forge mkl-devel "cython>=3.1.0" meson-python cmake ninja
```
or via pip:
```bash
python -m pip install mkl-devel "cython>=3.1.0" meson-python cmake ninja
```
then build without pulling a fresh `mkl` into an isolated build:
```bash
python -m pip install --no-deps --no-build-isolation .
```

## CI/CD
- **Platforms in CI workflows:** Linux, Windows and macOS for the conda packages (`conda-package-cf.yml`, `intel-ci.yml`), Linux and Windows for the wheels (`intel-ci.yml`); the other workflows run on Linux
- **Python versions:** `conda-package-cf.yml` builds and tests the entries of the `python:` list in `conda-recipe/conda_build_config.yaml`, one build and one test job per entry. `intel-ci.yml` reads the same list for its conda packages and the Python classifiers in `pyproject.toml` for its wheels, with `ci/matrix.py`. The other workflows list their Python versions in the workflow file
- **Python 3.14 ABI selection:** conda jobs must request an explicit ABI, `3.14.* *_cp314` (GIL) or `3.14.* *_cp314t` (free-threaded). Once the recipes stopped constraining `python-gil`, a bare `--python 3.14` was observed to resolve to the free-threaded build, so it must not be relied on.
- **Python 3.15 ABI selection:** same as 3.14; conda jobs request `3.15.* *_cp315` (GIL) or `3.15.* *_cp315t` (free-threaded) explicitly.
- **Workflows:** `.github/workflows/`
  - `conda-package-cf.yml` — conda build/test using only conda-forge channel, set up like [conda-forge/mkl-service-feedstock](https://github.com/conda-forge/mkl-service-feedstock)
  - `intel-ci.yml` — Intel CI: builds and tests the conda packages and the wheels; see `ci/README.md`
  - `build-with-clang.yml` — Linux Clang compatibility
  - `build-with-standard-clang.yml` — standard Clang compiler compatibility validation
  - `build_pip.yml` — validates editable build
  - `pre-commit.yml` — code quality checks
  - `openssf-scorecard.yml` — security scanning
  - `coverity.yml` — weekly Coverity Scan static analysis
  - `zizmor.yml` — security scan of the GitHub Actions workflows with zizmor
  - `agent-guidance.yml` — checks the claims of every agent instruction file (the AGENTS.md files and `.github/copilot-instructions.md` today), and of the docs the manifest `.github/dokimi/repo.yaml` lists to scan as well, against the tree with dokimi; a failed claim, including a backticked name that no tracked file has, fails the job (on a pull request, only a failed claim its base does not have), and so does a claim that resolved before the change and no longer does; an unresolved one goes only to the job summary

## Distribution
- **Conda:** `conda-forge` and `https://software.repos.intel.com/python/conda`
- **PyPI:** `python -m pip install mkl-service`

## Usage
```python
import mkl
mkl.set_num_threads(4)               # Set global thread count
mkl.domain_set_num_threads(1, "fft")  # FFT functions run sequentially
mkl.get_version_string()             # MKL version info
```

## How to work in this repo
- **API stability:** Preserve existing function signatures (widely used in ecosystem)
- **Threading:** Changes to threading control must be thread-safe
- **CNR:** Conditional Numerical Reproducibility flags require careful documentation
- **Testing:** Add tests to `mkl/tests/test_mkl_service.py`, or `mkl/tests/test_mkl_memory.py` for `MKLMemory`
- **Docs:** MKL support functions documented in [Intel oneMKL Developer Reference](https://www.intel.com/content/www/us/en/docs/onemkl/developer-reference-c/2025-2/support-functions.html)

## Code structure
- **Cython layer:** `_py_mkl_service.pyx` and `_mkl_memory.pyx` + `_mkl_service.pxd` (C declarations)
- **C init:** `_mklinitmodule.c` handles Linux preloading (`dlopen(..., RTLD_GLOBAL)`) for MKL runtime
- **Windows loading helper:** `_init_helper.py` handles DLL path setup in Windows venv
- **Python wrapper:** `__init__.py` imports `_py_mkl_service` (generated from `.pyx`)
- **Version:** `_version.py`

## Notes
- RTLD_GLOBAL preloading is required on Linux (handled by `RTLD_for_MKL` context manager)
- MKL must be available at runtime (conda: mkl, pip: relies on system MKL)
- Do **not** add `mkl` to `[project].dependencies` in `pyproject.toml` (its PyPI wheel lacks `.dist-info`, which breaks `pip check`).
- Threading functions affect NumPy, SciPy, and other MKL-backed libraries

## Directory map
Below directories have local `AGENTS.md` for deeper context:
- `.github/AGENTS.md` — CI/CD workflows and automation
- `mkl/AGENTS.md` — Python/Cython implementation
- `mkl/tests/AGENTS.md` — unit tests
- `conda-recipe/AGENTS.md` — conda packaging
- `examples/AGENTS.md` — usage examples

---

For broader IntelPython ecosystem context, see:
- `mkl_umath` (MKL-backed NumPy ufuncs)
- `mkl_random` (MKL-based random number generation)
- `mkl_fft` (MKL-based fast fourier transform functions)
- `dpnp` (Data Parallel NumPy)
- `dpctl` (Data Parallel Control)
