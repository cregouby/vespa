## R CMD check results

0 errors | 1 warning | 0 notes

* This is a new submission.
* Checked with R 4.6.1 on macOS (aarch64) and Ubuntu 24.04 using
  `R CMD check --as-cran`.

### WARNING: checking compiled code

The compiled shared library references `std::cerr`, `std::cout`,
`abort`, `exit`, and `rand`. These symbols originate from the CGAL
header-only library (a system dependency, not bundled), specifically:

- `abort`/`exit`: CGAL's `assertions_impl.h` defines inline failure
  functions (`assertion_fail`, `precondition_fail`, etc.) whose
  switch/case always compiles branches for `std::abort()` and
  `std::exit()`, even when the configured behaviour is
  `THROW_EXCEPTION`. `-DCGAL_NDEBUG` disables the assertion macros
  but cannot eliminate these symbols from the compiled functions.
- `std::cerr`/`std::cout`: used in CGAL template code (e.g.
  `Alpha_wrap_3.h`, `smooth_shape.h`) in unconditional error-reporting
  paths that are not behind debug guards.
- `rand`: referenced by CGAL's internal random-number utilities.

None of these calls originate from the package's own C++ code. They
are instantiated when CGAL header templates are compiled. The package
cannot modify or suppress them without patching CGAL itself.

## System requirements

This package requires CGAL (>= 5.5), Ceres Solver (>= 2.0), Eigen (>= 3.2),
Boost headers, and VTK (>= 9.4). VTK is provided through the 'rvtk' package,
which uses a system installation when available and otherwise supplies
pre-built static libraries. The 'Vespa' C++ sources are bundled in
`tools/vespa-src` (BSD-3-Clause, see `tools/vespa-src/License.txt` and
`inst/COPYRIGHTS`) and are compiled at install time. `configure` does not
access the network.

## Method references

There are no published references describing the methods in this
package. The package provides R bindings to existing CGAL/VTK mesh
processing algorithms.
