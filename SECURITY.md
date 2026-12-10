# Security policy

## Supported versions

| Version | Supported |
|---|---|
| 4.2.x | ✅ |
| 4.1.x (upstream) | upstream tracker |

## Reporting

Private advisory. Include version, Windows build, the file type, and whether a third-party plugin was loaded.

In scope: decoder memory safety (RAW, HEIC, PDFium), shell extension handling, plugin loading rules, placeholder fetch handling.

## Targets

Ack 48 h · assessment 5 days · fix 10 days for high severity (decoder RCE class).

## Critical class

* Any decoder crash reachable from a plain space-press on an untrusted file.
* Any plugin loaded from outside its folder or without signature checks.
* Placeholder fetches following unexpected redirects with credentials attached.

## Build provenance

* Tag linked in release notes; Release build on a clean VM (Windows 11 23H2, .NET 8 pinned).
* Decoder versions listed in `docs/dependencies.md` with upstream advisories watched.
* `SHA256SUMS.txt` per release, SHA-256 sums in each release note.

## Sandboxing note

Decoders run in the preview process with a lowered token where Windows allows it. A decoder crash kills the preview, not Explorer.
