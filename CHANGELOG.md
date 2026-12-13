# Changelog

All notable changes to this project will be documented in this file following
the [Keep a Changelog](https://keepachangelog.com/) format.



## [Unreleased]

## [1.2.29] - 2026-12-13

### Changed

- `--set` values are parsed with pydantic-core (`pydantic_core.from_json`, through the existing
  `pydantic` dependency) instead of orjson, on every interpreter, free-threaded 3.14t and 3.15t
  included. orjson is no longer a dependency: it ships no free-threaded build and carries four
  unpatched advisories (PYSEC-2026-4403 to 4406). `NaN`, `Infinity`, a number that overflows a
  float and a lone surrogate escape still leave the value the string typed. An integer beyond the
  64-bit range now keeps its exact value (orjson read it as a float), and a value nested deeper
  than 200 levels now stays the string typed (orjson parsed up to 1024).

### Changed

- orjson is no longer a dependency: no code imported it, it ships no free-threaded build and it
  carries four unpatched advisories (PYSEC-2026-4403 to 4406).

## [1.2.28] - 2026-12-02

### Fixed

- `finanzonline-databox --traceback` and `finanzonline-databox --no-traceback` without a
  subcommand print the help and exit `0`, like a bare `finanzonline-databox`. They used to run an
  empty placeholder that printed nothing. The `cli_main` and `behaviors.noop_main` placeholders
  are removed.

## [1.2.27] - 2026-11-18

### Changed

- `lib_layered_config>=8.1.0`: `DeployAction` (and `DeployResult`) are imported from the package
  root instead of the `lib_layered_config.examples` shim, which lib_layered_config 9.0.0 removes.

## [1.2.26] - 2026-11-12

### Fixed

- A failure while shutting down logging no longer replaces the command's result: `main()` used to
  end in a `RuntimeError` traceback ("Queue worker failed to stop within the allotted timeout") when a
  log sink such as an unreachable Graylog stalled lib_log_rich's queue, losing the exit code of a
  finished command. It now prints one warning on stderr and keeps the exit code.
- `notebooks/Quickstart.ipynb` installs the checkout it runs in, so CI's "Execute notebooks" job
  tests the commit under test. It used to install `git+https://github.com/...` every time, which is
  the pushed default branch, so a pull request's notebook run tested the code already there.
  Outside a checkout (a downloaded notebook) it still installs from GitHub.

- The test suite no longer reads the app and host configuration layers of the machine it runs on.
  An autouse fixture points lib_layered_config's three app-root variables (`LIB_LAYERED_CONFIG_ETC`,
  `_MAC_APP_ROOT`, `_PROGRAMDATA`) at an empty directory under `tmp_path`. Before, a system-wide
  deploy setting `[app] language = "de"` turned two English CLI assertions red on that machine while
  CI stayed green.
- The test suite no longer reads the developer's own user configuration layer. A new autouse fixture,
  `user_layer_in_tmp_path`, points the user layer (`XDG_CONFIG_HOME`, `LIB_LAYERED_CONFIG_MAC_HOME_ROOT`,
  `_APPDATA`, `_LOCALAPPDATA`) at an empty directory under `tmp_path`; it leaves `HOME` alone, because
  git and uv read it.
- The doctests under `src/` no longer run against the machine's configuration layers: a fixture in
  `tests/conftest.py` never reaches them. The two layer redirects now live in a rootdir `conftest.py`,
  their variable lists in `tests/layer_roots.py`; pyproject sets `testpaths` to include `src` and
  `tests` (which keeps the root `conftest.py` out of doctest collection) and adds `tests` to
  `pythonpath` and pyright's `extraPaths`. A test checks that every doctest collected from `src/` gets
  both redirects.

### Changed

- Requires `lib_log_rich>=8.2.0`, which backs off from an unreachable Graylog instead of stalling
  the log queue.

## [1.2.25] - 2026-10-24

### Changed

- Raise the btx_lib_mail floor to 4.6.0.

## [1.2.24] - 2026-10-15

### Fixed

- The source distribution ships only the package, its tests, its docs, `README.md`, `LICENSE`,
  `CHANGELOG.md` and `pyproject.toml` (an include list). Earlier sdists also carried every other
  root file and, in a local build, anything hidden only through `.git/info/exclude` or a nested
  `.gitignore`. `tests/test_packaging.py` builds the sdist and wheel and checks both; `hatchling`
  joins the dev extra for it.

### Changed

- Ruff selects `C90` (mccabe), so a function over cyclomatic complexity 10, the house hard limit,
  now fails `make test`; before, nothing enforced it.

### Tests

- The `os_windows`, `os_macos`, `os_linux` and `os_posix` markers now skip a test off its platform
  (`pytest_runtest_setup` in `tests/conftest.py`); registered in `pyproject.toml` alone they skipped
  nothing, so a test trusting its marker ran everywhere. `tests/test_platform_markers.py` pins it.

## [1.2.23] - 2026-10-15

### Added
- Python 3.14 and 3.15 are supported versions: declared in the classifiers, so CI and `make test-all`
  run them.
- `uv.lock` is committed, and `[tool.uv] exclude-newer` sets a cooldown that keeps releases younger
  than it out of the lock. CI installs exactly the locked tree on push and pull request; the nightly
  scheduled run still resolves afresh to catch upstream breakage early.

### Changed
- `INSTALL_en.md` and `INSTALL_de.md` explain why installing with uv protects against supply-chain
  attacks and why a plain `pip install` from PyPI does not.

## [1.2.22] - 2026-10-12

### Fixed
- **A digit-only SMTP user name or password, output directory, email format, language or
  `[lib_log_rich]` service or environment name no longer fails validation.** lib_layered_config
  reads an unquoted `.env` or environment value that spells a number losslessly as an int, so
  `EMAIL__SMTP_PASSWORD=123456` was refused with `Input should be a valid string`. Every config
  section model now reads such a number back as the text that was written (the credential fields
  already did); numeric settings still read as numbers and a boolean is still refused as text.

## [1.2.21] - 2026-10-05

### Fixed
- An all-digit participant ID, user ID, PIN or manufacturer ID written unquoted in `.env` or the
  environment (`FINANZONLINE__TID=123456789`) was refused with "Input should be a valid string":
  lib_layered_config reads such a value as a number, and from 7.0.0 does so in `.env` too. The
  four credential fields now keep the text as written; a leading zero (`0815`) was never converted.
  Requires `lib_layered_config>=7.0.0`.
- `python -m finanzonline_databox` now runs the same `cli.main()` as the console scripts, so a usage
  error or unknown command exits 2 under both (it exited 1 under `python -m`).

### Changed
- Raised dependency floors across major versions: lib_layered_config 7.0.1 (was 5.6.2), btx_lib_mail 3.0.1 (was 1.5.2), filelock 4.0.12 (was 3.32.5); the test suite passes against them. Also raised lib_log_rich to 6.3.8 and the remaining dependency and dev tool floors.
- `docs/systemdesign/module_reference.md` now describes the `cli` package as it is (`cli/_app.py`, `_commands.py`, `_error_handling.py`, ...) instead of a single `cli.py`.

## [1.2.20] - 2026-07-24

### Fixed
- CI red on latest ruff (0.16.0): the release widened ruff's own default rule set from
  ~213 to ~920 rules whenever a project has no explicit `[tool.ruff.lint].select`, which
  this repo never had. Added an explicit curated `select` (matching the bitranox py-cli
  template) to pin the lint policy instead of drifting with every ruff release.
- `PLR0917`/`PLR0913` (too many positional/total arguments): made CLI command callbacks,
  internal helpers, and use-case methods keyword-only past their first natural positional
  argument, updating every call site. Click already calls command callbacks by keyword
  (`ctx.invoke(callback, **ctx.params)`), so this is not a behaviour change.
- `FBT001`/`FBT002` (boolean positional trap): converted boolean parameters to
  keyword-only across the CLI, application, and adapter layers.
- Two duplicate `style` attributes on the same `<td>` in the error-notification HTML
  email (`email_adapter.py`) silently dropped the intended red/bold styling; merged
  into a single `style` attribute.
- Doctest `NameError: name 'date' is not defined` in `domain/models.py`: an automated
  `TC003` import-sorting fix moved `date`/`datetime` into a `TYPE_CHECKING` block that a
  runtime doctest still relied on; the doctests now self-import what they need.

### Changed
- Removed non-ASCII en/em dash characters from docstrings and comments across
  several modules (`RUF002`), replacing them with plain ASCII hyphens.
- `config_show.display_config` was refactored into small single-purpose helpers
  (`_display_json`, `_display_human`, `_echo_section`, `_echo_value_line`) to fix
  `PLR0912` (too many branches) and `PLC0206` (dict iteration without `.items()`) and to
  remove duplicated TOML-line formatting.
- `i18n.py`'s module-level translation/language state moved from bare globals mutated
  via the `global` statement (`PLW0603`) into a single `_TranslationState` dataclass
  instance whose attributes are mutated instead.
- Renamed the `display_config`/`cli_config` `format` parameter to `output_format`
  (`A002`: shadowed the `format` builtin); the `--format` CLI flag is unchanged.
- Extracted several long HTML style-attribute string literals in `email_adapter.py`
  into named module-level constants to satisfy the line-length limit and cut
  duplication (`_DIAG_CONTENT_BOX_STYLE`, `_STRIPE_ROW_STYLE`, etc.).
- `__init__conf__.print_info` now writes via `click.echo` instead of `print` (`T201`),
  matching the rest of the codebase's CLI output convention.
- `logger.error(..., exc_info=True)` in `mail.py` replaced with `logger.exception(...)`
  (`G201`).

## [1.2.19] - 2026-07-20

### Changed
- Bump the `btx_lib_mail` floor to `>=1.5.0` and forward its `transport`
  delivery seam through `send_email` and `send_notification`. btx_lib_mail
  1.5.0 streams messages over BDAT/DATA instead of `smtplib.sendmail`, so the
  mail tests that stood in a `MagicMock` for `smtplib.SMTP` no longer satisfied
  the wire protocol and every send failed. They now inject a `Transport`
  double at the library's own port.
- Bump the `filelock` dependency floor to `>=3.31.1`.

### Documentation
- List `btx_lib_mail` and `orjson` under Key Dependencies, which had been
  omitted despite both being declared dependencies.

## [1.2.18] - 2026-07-19

### Changed
- Bump `btx_lib_mail` floor to `>=1.4.0` and wrap the SMTP password in
  `pydantic.SecretStr` when building the `ConfMail` transport config, matching
  btx_lib_mail 1.4.0 which now stores `smtp_password` as a `SecretStr`.
- Declare the `pydantic` dependency that the mail adapter now imports directly.

## [1.2.17] - 2026-06-14

### Changed
- Added a `typed_click.py` facade wrapping rich-click's `option` / `version_option` / `argument` decorators behind explicit, fully-known signatures, keeping the CLI strict-clean under pyright 1.1.410 (`reportUnknownMemberType`) without disabling the rule (ignore isolated to the facade).
- Bumped internal dependency floors: `lib_cli_exit_tools>=2.3.2`, `lib_log_rich>=6.3.5`, `lib_layered_config>=5.5.2`, `btx_lib_mail>=1.3.2`.

## [1.2.16] - 2026-03-26

### Fixed

- Fixed TOML syntax error in `pyproject.toml` (missing comma in `ignore-vulns` array)

### Changed

- Updated pip-audit CVE exclusion list (added CVE-2026-4539, CVE-2026-25645)

## [1.2.15] - 2026-03-09

### Changed

- Split monolithic `cli.py` (1641 lines) into `cli/` package with focused submodules (`_app`, `_commands`, `_error_handling`, `_helpers`, `_notifications`)
- Added Clean Architecture import-linter contract enforcing domain/application/adapter layer boundaries
- Raised test coverage threshold from 82% to 87% (actual coverage ~90%)
- Marked real SMTP integration tests with `local_only` and `integration` markers

## [1.2.14] - 2026-03-09

### Fixed

- Fixed `test_list_with_unread_option` failing due to CliRunner merging log output into stdout
- Added warning logs for three silent error-swallowing patterns in config parsing (`parse_string_list`, `_parse_email_format`, output dir resolution)

### Changed

- Extracted duplicate SOAP helpers (`is_maintenance_page`, `extract_xml_error_content`) into shared `_soap_utils.py` module
- Merged duplicate `_build_list_diagnostics`/`_build_download_diagnostics` into single `_build_diagnostics`
- Merged duplicate `_handle_list_exception`/`_handle_download_exception` into single `_handle_operation_exception`
- Deduplicated `parse_string_list`  -  single definition in `config_schema.py`, re-exported from `config.py`
- Simplified missing-fields validation in `load_finanzonline_config` using dict comprehension
- Removed dead `if TYPE_CHECKING: pass` block from `databox_client.py`
- Updated pip-audit ignore list for system-level vulnerabilities (CVE-2025-8869, CVE-2026-25990)

## [1.2.13] - 2026-02-13

### Fixed

- Fixed shellcheck (SC1083) and shfmt formatting issues in `reset_git_history.sh`
- Added missing `tests/__init__.py` so `from tests.fakes import ...` works with bare `pytest` (not only `python -m pytest`)

## [1.2.12] - 2026-02-01

### Fixed

- Fixed macOS CI test failures in `test_attachments_are_included` and `test_missing_attachment_raises` caused by `btx_lib_mail` security restrictions blocking `/var` directory (macOS: `/var` → `/private/var` where pytest creates temp files)

## [1.2.11] - 2026-01-29

### Changed

- Changed `pyright` dev dependency to `pyright[nodejs]` for bundled Node.js runtime support

## [1.2.10] - 2026-01-07

### Added

- Added `applied_filters` field to `SyncResult` dataclass to track which filters were applied
- Added `applied_filters` to JSON output format for programmatic access

### Changed

- Improved sync statistics display with clearer labels and aligned colons:
  - "Retrieved" shows total entries from API (`total_retrieved`)
  - "After Filter [Unread, UID:xxx]" shows entries after filter with applied filter names
  - "Skipped (exists)" clarifies that skipped means file already exists locally
- Updated API reference documentation (EN/DE) with new `SyncResult` fields and statistics output example

## [1.2.9] - 2026-01-07

### Changed

- Use `lib_log_rich.flush()` API instead of internal queue access for log flushing
- Bumped `lib_log_rich` dependency to `>=6.2.0` for `flush()` support

### Fixed

- Improved sync statistics display with clearer labels and aligned colons:
  - "Retrieved" shows total entries from API (`total_retrieved`)
  - "After Filter [Unread, UID:xxx]" shows entries after filter with applied filter names
  - "Skipped (exists)" clarifies that skipped means file already exists locally
- Added `applied_filters` field to `SyncResult` to track which filters were applied
- Added `applied_filters` field to JSON output format

## [1.2.8] - 2026-01-07

### Fixed

- Fixed log output ordering: drain async console queue and flush streams before printing sync statistics, ensuring chunk progress logs appear before the summary

## [1.2.7] - 2026-01-07

### Fixed

- Attempted fix for log output ordering (incomplete - only flushed standard handlers, not lib_log_rich async queue)

## [1.2.6] - 2026-01-07

### Added

- Added `total_retrieved` field to `SyncResult` to track raw API count before filtering

### Changed

- Sync log now shows date range: `Starting databox sync (2026-01-01 to 2026-01-07) to /path`
- Chunk progress now shows both raw API count and filtered count: `Chunk 1 (days 0-7): 5 from API, 3 after filter - 2 unread`
- `_sum_sync_stats()` and `_aggregate_sync_results()` now aggregate `total_retrieved` across chunks

## [1.2.5] - 2026-01-07

### Added

- Added `unread_listed` field to `SyncResult` dataclass to track unread entry count per sync operation
- Added chunk progress logging during sync: `Chunk N (days X-Y): Retrieved N entries - N unread`

### Changed

- Sync operations now display per-chunk progress with entry counts and unread status
- `_sum_sync_stats()` and `_aggregate_sync_results()` now aggregate unread counts across chunks

## [1.2.4] - 2026-01-07

### Changed

- Error emails now render the HTML server response as formatted content (readable maintenance message) in addition to showing the source code in a collapsible section
- Renamed i18n keys: "Server Response (HTML)" → "Server Message" and added "HTML Source Code" for the collapsible source section

## [1.2.3] - 2026-01-07

### Added

- Added `XMLSyntaxError` handling in SOAP clients to detect when FinanzOnline returns HTML instead of XML
- Added maintenance page detection: when HTML response contains `/wartung/`, error type is set to "DataBox in Wartung"
- Added HTML content display in error notification emails - server response is shown in a collapsible section
- Added `_is_maintenance_page()` and `_extract_xml_error_content()` helpers in databox_client.py and session_client.py

### Changed

- Error emails now include the full HTML server response in diagnostics when XML parsing fails
- Email subject shows "DataBox ERROR: sync - DataBox in Wartung" when maintenance page is detected
- Maintenance errors are now marked as retryable
- Diagnostic values in HTML emails are now properly HTML-escaped to prevent rendering issues

## [1.2.2] - 2025-12-28

### Added

- Added tests for `_normalize_path_string()` helper with Windows/Linux path conversion coverage

### Changed

- Updated `defaultconfig.toml` documentation with cross-platform path examples for UNC paths

## [1.2.1] - 2025-12-28

### Added

- Added cross-platform path support: forward slashes (Linux-style) now work on Windows for all path settings like `output_dir`. This is especially useful for UNC paths which would otherwise require escaped backslashes (e.g., `//server/share/folder` instead of `\\\\server\\share\\folder`).

### Changed

- Changed default email format from `both` to `html`

## [1.2.0] - 2025-12-28

### Added

- Added Pydantic config schema models (`config_schema.py`) for type-safe configuration validation at boundaries
- Added lenient validators for JSON string parsing from .env files (handles `'["item1", "item2"]'` format)
- Added `validate_config()` function for config boundary validation
- Added `ErrorTypeInfo` dataclass for structured error type mapping in CLI
- Added `FilesystemErrorHint` dataclass replacing raw dict for filesystem error hints
- Added module-level validation for return code dict consistency

### Changed

- Changed `read_filter` parameter from `str` to `ReadFilter` enum in use cases and CLI
- Replaced magic number `-4` with `RC_DATE_PARAMS_REQUIRED` domain constant in session_client.py
- Updated config.py and mail.py to use Pydantic validation instead of unsafe `cast()` operations
- Documented enum serialization contract in formatters.py (`_entry_to_dict()`)

### Fixed

- Fixed string/enum type mismatch where `read_filter` was typed as `str` but compared against `ReadFilter` enum
- Fixed unsafe cast operations in config loading that could silently fail
- Fixed timeout not being applied to zeep SOAP clients - `_timeout` parameter is now passed to `Transport` in both `FinanzOnlineSessionClient` and `DataboxClient`
- Fixed implicit base64 error handling in `_decode_content()` - now catches `binascii.Error` and raises `DataboxOperationError` with full diagnostics

## [1.1.0] - 2025-12-28

### Added

- Added `FilesystemError` exception class with user-friendly error messages for filesystem operations (permission denied, disk full, read-only filesystem, path too long, etc.)
- Added `filesystem_error_from_oserror()` helper to convert `OSError` to localized `FilesystemError` with actionable hints
- Added filesystem error handling in `DownloadEntryUseCase` and `SyncDataboxUseCase` for `mkdir()` and `write_bytes()` operations
- Added CLI hints for filesystem errors (e.g., "Use --output to specify a different directory")
- Added translations for filesystem error messages in German, Spanish, French, and Russian

## [1.0.1] - 2025-12-28

### Fixed

- Fixed `config-deploy --force` showing misleading "Use --force" message when files already have identical content. Now shows "All configuration files are already up to date" instead.
- Fixed Windows CI test failure in `test_output_dir_expands_tilde` - path comparison now uses `Path.name` and `Path.parent.name` instead of string with forward slashes.
- Fixed `_parse_date()` in databox_client to correctly extract date from datetime objects (datetime is a subclass of date, so order of isinstance checks matters).
- Fixed `isinstance()` checks in `_check_session_valid()` by moving `DataboxListRequest` and `DataboxDownloadRequest` imports out of `TYPE_CHECKING` block.

## [1.0.0] - 2025-12-27

Initial release
