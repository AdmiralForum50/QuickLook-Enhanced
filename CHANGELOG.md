# Changelog

All notable changes to **QuickLook — Enhanced**.
Format: Keep a Changelog · SemVer. Fork history starts at 4.2.0.

## [Unreleased]

### Added

### Changed

### Fixed

## [4.2.1] — 2026-12-10

### Added
- Low-RAM mode: 1 200 px cap, single-thread decode, CPU colour path.
- Battery profile throttles decode and disables video autoplay.

### Fixed
- Shell hook died for good after two Explorer restarts in under 10 s.
- HEIC previews of 10-bit phone images showed banding on HDR-capable displays.
- Archive listing held the file handle open, blocking delete until close.

### Changed
- Installer signed; update check defaults to weekly.

## [Unreleased]

### Added

### Changed

### Fixed

## [4.2.0] — 2026-11-27

### Added
- RAW previewers (CR2, CR3, NEF, ARW, RAF, DNG) with EXIF sidebar, thumbnail-first.
- HEIC and AVIF via libheif, HDR-aware.
- Archive listing with per-entry compressed size; no extraction.
- Font sample grid.
- PDF page rail, text layer, print / copy.
- OneDrive and Dropbox placeholder fetch on space, with progress and retry.
- GPU video decode and hardware colour path.
- Plugin SDK (`qlpx`), per-type toggles.
- CLI: `--settings`, `--plugins`, `--disable`.

### Changed
- Preview render path allocation-free per frame; full decode deferred to 1:1 zoom.

## Upstream baseline (inherited)

* 4.1.0 — 2026-06-20 — .NET 8 migration.
* 4.0.2 — 2026-01-14 — video overlay fixes.
