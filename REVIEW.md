# Review instructions for mkl-service

Python control layer for oneMKL, imported by NumPy/SciPy users and by mkl_fft, mkl_random, mkl_umath and dpnp.
"Breaking" here means: a public name, argument or accepted string in `mkl/__init__.py` changes; an `MKLMemory`
safety invariant is lost; the package stops building or importing on a supported MKL, Python (GIL or
free-threaded) or OS; or `pip check` fails in an installed environment.

## Severity in this repository
- **Critical**: use-after-free, dangling or torn reads in `MKLMemory` (realloc vs. exported buffers, copy
  constructor, `tobytes`); releasing the GIL across a check-then-store; importing `mkl` re-enabling the GIL on
  free-threaded Python (`# cython: freethreading_compatible=True` dropped, or `Py_MOD_GIL_NOT_USED` no longer
  declared under `Py_GIL_DISABLED` in `_mklinitmodule.c`); `_mklinit` no longer preloading MKL.
- **High**: removing or renaming a public function, keyword or accepted string without a CHANGELOG "Removed"
  entry; an MKL constant used outside the version-compat shim; `mkl` added to `[project].dependencies`; a
  build/linker change that breaks one platform (macOS rpath, Windows DLL lookup); a change to code under `mkl/`
  with no test, or a test that passes without reaching the code it claims to cover; renaming the conda
  workflow's `Build (...)`/`Test (...)` checks in `conda-build-test.yml` (the master ruleset requires the 3.14
  `Test` checks by name).
- **Medium**: a Python version added or dropped for the conda packages but not the wheels (or the reverse);
  AGENTS.md or README left stale by an added/renamed/removed file or workflow; a
  PR description that claims something the diff does not do.
- **Low (nit)**: missing CHANGELOG line; wording in docs; copyright year in a new file. At most 3 low findings
  per review.

## Always check
1. A removed or renamed name in `mkl/__init__.py` `__all__`, a changed signature in `_py_mkl_service.pyx`, or a
   dropped accepted string (ISA, CNR branch, domain) without a CHANGELOG "Removed" entry.
2. A bug fix or behaviour change in `mkl/` code with no test in `mkl/tests/`.
3. A Python version added or dropped in only one of the `python:` list of `conda-recipe/conda_build_config.yaml`
   (conda packages) and the `pyproject.toml` classifiers (wheels).
4. Code, build or packaging PRs without a CHANGELOG.md line under `## [dev]` ending in `[gh-N](...)` (low).
5. An added, renamed or removed workflow, file, build option or test module that the AGENTS.md lists, README
   build section or `ci/README.md` still describe the old way.
6. A PR description that contradicts the diff (claims a dependency, platform or workflow the diff does not add).

## Releases, backports, bot bumps
- Release PR: `mkl/_version.py` and the CHANGELOG heading carry the same version; the date is in the heading
  only. The next PR sets `X.Y+1.0dev0` and an empty `## [dev] (MM/DD/YYYY)` stub. No extra CHANGELOG sections
  beyond Added / Changed / Removed / Fixed.
- A backport to `maintenance/*` names the PR it backports; check the diff matches that PR.
- Dependabot (`autoupdate` label): check the SHA matches the version comment; report only behaviour the bump
  changes (a pre-commit hook that now rewrites or rejects files, a dropped Python version).

## Do not report
- Style and lint enforced by pre-commit here: black, isort, flake8 (+docstrings, bugbear), cython-lint,
  double-quote-cython-strings, clang-format, codespell, pylint `--errors-only`, shellcheck, gitleaks,
  pretty-format-toml, end-of-file/whitespace hooks; and a workflow finding actionlint or zizmor reported for
  this change.
- Missing tests for `ci/`, `.github/`, `conda-recipe/`, `meson.build`, `pyproject.toml` or docs, whatever else
  the PR touches: there is no test suite for them and CI runs are their test.
- A changed check or job name other than the conda `Build (...)`/`Test (...)` checks above, including wheel or
  `intel-ci.yml` rows that change with the Python matrix, unless the finding names the consumer that breaks.
- The internal check named `CI` (cicd.intel.com) when its log is not readable; say nothing rather than
  "cause unclear".
- CHANGELOG, AGENTS.md or README edits that accompany a code change as "out of scope": this repo requires them.
- Transient CI failures (HTTP/download errors) that maintainers mark unrelated.

## Evidence bar
- Cite file:line for every behavioural claim; for a race, name the two threads and the interleaving.
- For a build/compat claim, name the MKL version, Python ABI or platform that fails.
- Do not claim a NumPy-behaviour mismatch in `MKLMemory` without naming the NumPy behaviour
  (`PyArray_Resize`, `ndarray.resize(refcheck=...)`).
- Never give an overall "looks good" when a C, Cython or build file was not reviewed: list the skipped files
  and limit the verdict to what was read.
