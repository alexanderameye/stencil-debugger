# Changelog

All notable changes to this package will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!-- Headers should be listed in this order: Added, Changed, Deprecated, Removed, Fixed, Security -->

## [1.2.0] - 2026-12-31

### Added

- Added a secondary digit rendering debug style to choose from

### Changed

- Optimized stencil debug pass (https://github.com/alexanderameye/stencil-debugger/pull/3)

### Fixed

- Fixed warning X4000: use of potentially uninitialized variable

## [1.1.0] - 2025-02-21

### Added

- Added support for rendering all 0-255 stencil values instead of only 0-9 [@Je-n](https://github.com/Je-n727)

## [1.0.0] - 2025-02-19

### Added

- Added Stencil Debug renderer feature for debugging stencil buffer