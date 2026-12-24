# Changelog

All notable changes to the project will be documented in this file.

## [3.1.0] - 2026-12-24

### Added

- Added Python 3.15 support and CI coverage while retaining Python 3.10
  support. Updated lxml, Robot Framework, pandas and their dependencies.

### Changed

- Upgraded to xmlschema 4 and elementpath 5. Namespace matching still
  recognizes imports without a schema location. Malformed XSD files now
  report `XMLResourceParseError` instead of `ParseError`.

### Security

- Updated the development tools Black and Pylint to address
  CVE-2026-114134 and CVE-2026-114608, respectively.

## [3.0.0] - 2026-08-15

### Breaking changes

- Reworked internal package structure after the validation refactor.
  - Helper functionality was split into focused modules for paths, files,
    namespaces, schema management, schema resolution, validation and result
    reporting.
  - Code that imported non-keyword internals directly may need to update import
    paths.

### Added

- Added selectable validation backends:
  - `auto` uses the fast lxml-backed validation path when possible and falls
    back to xmlschema where needed.
  - `lxml` forces lxml-backed validation.
  - `xmlschema` preserves the richer xmlschema-backed validation path.
- Added validation backend selection at library import time, keyword-call time
  and through a dedicated Robot Framework keyword.
- Added convenience keywords for inspecting and changing the active validation
  backend.
- Added generated benchmark reports under `docs/benchmarks/`.
- Added scenario-level benchmark comparison reports for both `lxml` and
  `xmlschema`.
- Added backend comparison reports for comparing `lxml` and `xmlschema`
  validation behavior.

### Changed

- Improved validation performance for large XML files and error-heavy
  scenarios by introducing the lxml-backed validation path.
- Added caching for compiled lxml schemas in the schema manager.
- Refactored validation orchestration into smaller, more focused source
  modules and classes.
- Split validation internals into focused modules for paths, files, namespaces,
  schema management, schema resolution, validation execution and result
  reporting.
- Reorganized unit tests so test modules map directly to the source modules
  they cover.
- Extended unit and integration coverage for backend selection, validation
  behavior and refactored internals.
- Improved README structure and added guidance on when the library is useful.
- Updated README guidance around project structure, validation backends,
  benchmarks, benchmark reports and contribution workflows.
- Updated validation-flow documentation, Mermaid diagrams and project-structure
  documentation.
- Moved diagram documentation from `docs/images/` to `docs/diagrams/`.
- Regenerated Robot Framework keyword documentation.
- Refreshed generated unit/integration test documentation.

### Fixed

- Fixed README links to published benchmark reports.
- Removed duplicate benchmark HTML reports from ignored benchmark result
  folders.

## [2.1.1] - 2026-07-14

### Changed

- Modernized type hints across XML validator modules.

### Security

- Updated `lxml`, `black`, and `pytest` to address Dependabot security alerts.

## [2.1.0] - 2026-03-19

### Added

- Error table in Robot Framework log output
  - Provides a structured overview of validation errors.
  - Improves readability and analysis of validation results.
  - Enables easier filtering and inspection of errors within logs.

### Changed

- Updated the keyword documentation accordingly.
- Integration test setup adjusted
  - Added required directory placeholders (e.g. `.gitkeep`) to ensure test stability across environments.
  - Ensures consistent execution of integration tests regardless of filesystem state.

### Notes

- Unit test execution remains unchanged.

## [2.0.0] - 2025-06-14

### Breaking changes

- Changed default behavior of the `fail_on_errors` setting.
  - When using the `Validate Xml Files` keyword, test cases that detect validation errors (of any kind) will have FAIL status.
  - Previously, test cases received a PASS status, even when validation errors were found, unless `fail_on_errors=True` was explicitly set.
  - This change improves alignment with common validation expectations and was motivated by user feedback.
  - To preserve the old behavior, explicitly set `fail_on_errors=False` either during library import or per keyword call:
  
    ```robot
    Library    XmlValidator    fail_on_errors=False
    ```

    Or:

    ```robot
    Validate Xml Files    path/to/file.xml    fail_on_errors=False
    ```

Note:

The library's batch validation behavior remains unchanged. That is, `fail_on_errors=True` does *not* short-circuit the validation process in any way.

For example
- If you validate fifteen XML files and five of them contain schema violations or other errors, all files will still be processed.
- Errors are simply collected throughout the run and reported collectively, only after the final file has been (fully) processed.
- The test case will fail (assuming `fail_on_errors=True`) only after all files have been checked, ensuring comprehensive diagnostics.

### Added

- Support for setting `fail_on_errors` also at the *library import level*
  - Applies to all calls to `Validate Xml Files` unless explicitly overridden during keyword call (see also earlier/above).
  - Improves usability and test readability.

- New Robot Framework demo test suite containing 8 self-contained test cases.
  - Demonstrates key features:
    - Single and batch XML validation
    - Schema matching by filename and namespace
    - Custom error facets
    - Malformed XML handling
    - XSD includes/imports
    - CSV export
  - Serves as a quickstart reference for users exploring the library.

- `ROADMAP.md` to document planned features and/or improvements.

### Changed

- Integration test suite updated to support and validate the new `fail_on_errors` behavior.
  - Tests now reflect expected `FAIL` or `PASS` statuses depending on configuration.
  - Verifies both default (library-level) and keyword-level overrides.
- Minor changes in the Robot Framework logging (based on user feedback).
  - Changed some from level=WARN to level=INFO.
  - Some got commented out.
  - Some indentation changes as well.
- Fixed unit tests that now failed due to aforementioned changes in the logging.
- Changed documentation (README.md, keyword documentation, etc.) to reflect additions and changes in this version.

## [1.0.1] - 2025-06-09
- Refactor: simplify the __init_() method of class XmlValidator

## [1.0.0] - 2025-04-04
- Implement Robot Framework test library for XML validation against XSD schemas.
- Add unit tests using pytest.
- Add integration tests using Robot Framework.
- Add user and technical documentation.
- Add Makefile for standard development tasks.
- Add GitHub Actions for CI/CD.
- Use Poetry for dependency and release management.
