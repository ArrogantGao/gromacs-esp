# Repository Guidelines

## Project Structure & Module Organization
- `src/gromacs/`: core `libgromacs` modules (including PME/ESP and simulation internals).
- `src/programs/`: executable entry points, including `gmx` and `mdrun`.
- `src/**/tests/`: module-level C++ unit and integration tests.
- `tests/`: top-level CTest/regression wiring; physical validation assets under `tests/physicalvalidation/`.
- `api/`: installable APIs (`gmxapi`, `nblib`, and legacy headers).
- `python_packaging/`: Python packaging and related test/lint helper scripts.
- `docs/`: install guide plus user/developer manuals.
- `gromacs_bench/`: benchmark inputs and SLURM scripts for ESP/PME runs.

## Build, Test, and Development Commands
Use out-of-source builds:
```bash
cmake -S . -B build -G Ninja -DREGRESSIONTEST_DOWNLOAD=ON
cmake --build build
cmake --build build --target tests
ctest --test-dir build --output-on-failure
```
- Verified cluster/module workflow (used in this repository):
```bash
module load gcc fftw openmpi cmake
cmake -S . -B build-module-simd -DREGRESSIONTEST_DOWNLOAD=OFF -DGMX_GPU=OFF
cmake --build build-module-simd -j 16
```
- Add `-DGMX_BUILD_OWN_FFTW=ON` if FFTW is not preinstalled.
- `cmake --build build --target check` rebuilds and runs test suites together.
- For Python-side checks (when touching `python_packaging/`), use `python_packaging/scripts/run_full`.

## Coding Style & Naming Conventions
- C/C++ formatting: 4-space indentation, no tabs, braces on their own lines, and lines under 120 chars.
- Python formatting: Black style with repository config (`black --config .black.toml .`).
- Naming: C code uses lowercase with underscores (public API commonly `gmx_*`); C++ uses `CamelCase` types, `lowerCamelCase` functions/variables, and trailing underscores for members (`value_`).
- Run formatting/check scripts before review: `admin/clang-format.sh check` and relevant `admin/clang-tidy.sh` checks.

## Testing Guidelines
- Frameworks: GoogleTest for C++ unit tests (run through CTest), plus Python `pytest` flows in `python_packaging/scripts`.
- Place tests in matching module paths, e.g., `src/gromacs/<module>/tests/<feature>.cpp`.
- Keep tests fast and deterministic; add or update tests for every behavior change.
- When a CTest target fails, rerun the specific `bin/*-test` binary for clearer diagnostics.

## Commit & Pull Request Guidelines
- Recent history favors short, imperative commit subjects (e.g., `Fix citation formatting`, `add ewald_rtol`).
- Keep each commit focused; split refactors from functional changes.
- Link issues when relevant using `Fixes #<id>` or `Refs #<id>` (see `docs/dev-manual/commitstyle.rst`).
- PRs should include motivation, scope, and verification evidence (commands run, test results, and benchmark notes for performance-sensitive changes).
