# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.33.8] - 2026-12-21
- Use `File::set_times` from `std` instead of the deprecated `filetime` functions, and drop the `filetime` dependency. This needs Rust 1.75, so `rust-version` is raised to 1.75.
- ESP-IDF tools installer: accept the `linux-armhf` platform, and ignore platforms not known yet, in `tools.json`. The `esp-emu` tool of ESP-IDF master lists `linux-armhf`, which failed the installation of every tool.

## [0.33.7] - 2026-10-20
- Semi-breaking: update `bindgen` to 0.72.1, which fixes opaque structs (e.g. `_reent` with only an `_address` field) generated with libclang 22 (https://github.com/esp-rs/esp-idf/issues/619). Note that since the `bindgen` API is also part of the `embuild` API - strictly speaking, this should've been released as a minor version bump. But looking at downstream crates, this would seemingly bring more harm than good, hene the patch version bump only.

## [0.33.6] - 2026-10-20
- `git::Repository::clone_ext`: when an existing clone is reused, run `git submodule update --init --recursive`
  so that a clone interrupted while git was still populating the submodules is repaired
- Pull fragment-defines from `cmake` into bindgen (https://github.com/esp-rs/esp-idf/issues/619)
- `cargo-elfsize` is renamed to `elfsize` and published under that name; it does not build
  anything, so it should not have been a cargo subcommand. `cargo-elfsize` is yanked.

## [0.33.5] - 2026-09-07
- `elfsize` module (feature `elf`): flash and RAM footprint of an ELF executable, and markdown
  reports comparing two builds, for firmware size tracking in CI
- `cargo-elfsize`: a cargo subcommand exposing the `elfsize` reports on the command line

## [0.33.4] - 2026-09-01
- `cargo::workspace_dir`: return the workspace root again on recent Rust nightlies (Cargo 1.100.0-nightly changed the build-script output layout from
  `<target>/[<triple>/]<profile>/build/<pkg>-<hash>/out` to
  `<target>/[<triple>/]<profile>/build/<pkg>/<hash>/out`)
- Fix the docs.rs build

## [0.33.3] - 2026-07-26
- kconfig - don't skip numeric configs

## [0.33.2] - 2026-07-16
- Add CACHEDIR.TAG to idf and pio temporary directories, to prevent Linux backups
  from picking them up (see TODO, no support is added for MacOS/Windows).
- Fix build on esp-idf master branch (new platform).

## [0.33.1] - 2025-07-27
- Fix a bug where the cmake utilities refused to work with CMake 4 due to a broken version check

## [0.33.0] - 2025-01-02

### Deprecated

### Breaking
- Module `espidf`: Support building with non-git repositories (#95)
- Module `espidf`: Provide tools exported env vars; do not assume that each installed tool is an executable binary
- Rename `BindgenExt::headers` to `Bindgen::path_headers` to avoid collision with the existing `bindgen::Builder::headers` method

### Added
- Add support for PlatformIO platform = native (#97)
- Re-export the `bindgen` crate as `embuild::bindgen::types` so that downstream crates can use it without having to add it as a dependency

### Fixed

## [0.32.0] - 2024-06-23
### Breaking
* bindgen: updated to the latest bindgen version. (#75)
* python: check_python_at_least() now returns a Result<PythonVersion> instead of Result<()>. (#85)
### Fixed
* git: speed up submodule git cloning by utilizing jobs. (#86)
* esp-idf: fix builds against idf >= v5.3 by introducing new export PATH logic. (#85)
* esp-idf: use correct overrides on platforms like MacOS for export PATH, etc. (#88)

## [0.31.4] - 2023-10-27
* PIO: Espressif MCUs esp32c2/c5/c6/h2 had a wrong Rust target assigned to them

## [0.31.3] - 2023-08-22
* New module, `espidf::sysenv` for easier propagation and consumption of the ESP IDF build settings of `esp-idf-sys`

## [0.31.2] - 2023-05-08
* Compatibility with PlatformIO 6.1

## [0.31.1] - 2023-03-20
* Compatibility with MacOS ARM64
* Generic notion of a GIT-based SDK (used by the `esp-idf-sys` bindings for the ESP IDF and by the `chip-sys` bindings for the Matter C++ SDK)

## [0.31.0] - 2022-12-09
* Bindgen dependency was bumped up to 0.63
