# Contributing

New previewers and decoder fixes are the core contributions. The bar is "does it survive a hostile file".

## Previewers

1. Implement `IPreviewHandler` under `src/Handlers/`.
2. Register the extension in `handlers.json` with a default-on flag.
3. Provide three samples: a normal file, a 0-byte file, and a truncated file.
4. Handlers must not block the UI thread and must release the file handle on close.

## Code

1. Branch from `main`.
2. `dotnet build QuickLook.csproj -c Release` clean, no new warnings.
3. No allocation in `RenderFrame`; full decode only on 1:1 zoom.
4. One topic per PR, screenshot for UI changes.

## Non-negotiables

* File handles released on close.
* Decoder exceptions caught at the handler boundary.
* Placeholder fetch never sends credentials cross-host.
* No telemetry without a toggle.

## Commits

`handler: …` `/ decoder: …` · `ui: …` · `perf: …` · `build: …`

## Licence

GPL-3.0.
