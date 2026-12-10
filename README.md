<div align="center">
  <img src="assets/banner.svg" alt="QuickLook — Enhanced" width="100%">
</div>

<h1 align="center">QuickLook — Enhanced</h1>

<p align="center">
  <b>Tap space, see the file, tap escape. 180+ formats — PDF, RAW, HEIC, archives, fonts — without opening a single app.</b>
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Download-Latest%20Release-2ea44f?style=for-the-badge&logo=windows&logoColor=white" alt="Download latest release"></a>
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Portable%20ZIP-No%20install-1f6feb?style=for-the-badge&logo=archive&logoColor=white" alt="Portable ZIP"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11 x64">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-4.2.1-60a5fa" alt="Version 4.2.1">
  <img src="https://img.shields.io/badge/license-GPL--3.0-blue" alt="GPL-3.0">
  <img src="https://img.shields.io/badge/upstream-QuickLook%204.1.0-lightgrey" alt="Upstream 4.1.0">
  <img src="https://img.shields.io/badge/formats-180%2B-informational" alt="Formats">
</p>

> **Unofficial enhanced fork.** Built on **QuickLook** by *QL-Win* and contributors (GPL-3.0). Not affiliated with the project. Credit at the bottom.

---

## Why this fork

QuickLook brought the macOS space-bar preview to Windows, and that one behaviour is enough on its own. But the format list had gaps exactly where Windows users live: RAW files from cameras, HEIC from phones, archive contents, font samples, cloud placeholders that are not really on disk.

Enhanced closes those gaps and makes the engine cheaper to run:

| | Upstream 4.1.0 | **Enhanced 4.2.1** |
|---|:---:|:---:|
| Space-bar preview, 100+ formats | ✅ | ✅ |
| RAW (CR3, NEF, ARW, DNG) with EXIF | ❌ | ✅ |
| HEIC / AVIF | partial | ✅ |
| Archive listing + compression sizes | ❌ | ✅ |
| Font sample grid | ❌ | ✅ |
| PDF page thumbnails + text layer | partial | ✅ |
| OneDrive / Dropbox placeholder fetch on space | ❌ | ✅ |
| GPU video decode, hardware colour path | ❌ | ✅ |
| Low-RAM mode (capped size, 5 % CPU) | ❌ | ✅ |
| Plugin SDK + per-type toggles | ❌ | ✅ |

Opening a preview allocates nothing per frame in the render path, and full decode waits until you actually zoom to 1:1.

---

## Screenshots

<div align="center">
  <img src="assets/screenshot-pdf.svg" alt="PDF preview with page rail" width="100%">
  <sub><b>Documents.</b> Page rail, text layer, print and copy — no Acrobat launch wait.</sub>
</div>

<br>

<div align="center">
  <img src="assets/screenshot-raw.svg" alt="RAW photo preview with EXIF" width="100%">
  <sub><b>RAW.</b> Embedded thumbnail first, GPU colour path, EXIF beside it, full decode only on demand.</sub>
</div>

<br>

<div align="center">
  <img src="assets/screenshot-settings.svg" alt="Previewer settings" width="100%">
  <sub><b>Settings.</b> Everything is a toggle; nothing phones home.</sub>
</div>

---

## Download

<table>
  <tr>
    <td width="50%" align="center">
      <h3>Installer <code>.exe</code></h3>
      <p>Recommended. Per-user install, start-with-Windows option, shell integration, uninstaller.</p>
      <a href="../../releases/latest"><b>QuickLook-Enhanced-Setup-4.2.1.exe</b></a><br>
      <sub>~9.7 MB · x64 · signed</sub>
    </td>
    <td width="50%" align="center">
      <h3>Portable <code>.zip</code></h3>
      <p>Unzip and run <code>QuickLook.exe</code>. Settings and plugin folder stay beside it.</p>
      <a href="../../releases/latest"><b>QuickLook-Enhanced-4.2.1-portable.zip</b></a><br>
      <sub>~10.9 MB · x64 · no install</sub>
    </td>
  </tr>
</table>

**Requirements:** Windows 10 21H2+ / Windows 11 · x64 · 120 MB free · .NET 8 bundled · no codec pack needed.

<details>
<summary><b>First launch: SmartScreen</b></summary>

**Windows protected your PC → More info → Run anyway.** One time; the installer is signed. QuickLook starts in the tray — there is no main window, that is normal.
</details>

---

## Quick start

1. Install or unzip, launch. The icon sits in the tray.
2. Select any file in Explorer and press **space**. Preview opens in place.
3. **Esc** closes it. Arrow keys move through the folder.
4. Trim what you do not want in *Settings → Previewers*.

Ctrl + mouse wheel zooms images, Ctrl + P prints a document, Ctrl + C copies text from a PDF. The preview never edits or locks the file.

---

## Format coverage

180+ handlers across documents, images, RAW, video, audio, archives, fonts, code and data files. RAW support covers Canon CR2/CR3, Nikon NEF, Sony ARW, Fuji RAF and DNG — embedded thumbnails first, so a 30 MB file previews in under half a second.

What it deliberately does **not** do: repair broken files, render 3D scenes, or execute macros from Office documents.

---

## Low-RAM mode

For 8 GB machines and battery work: previews are capped at 1 200 px, decode runs single-threaded, and the GPU colour path falls back to CPU. Memory tops out around 120 MB, at the cost of slower 1:1 zoom.

---

## Cloud placeholders

OneDrive and Dropbox files that exist only as placeholders are fetched on space, with a download progress bar in the preview. If the connection is down, QuickLook shows the placeholder metadata instead of hanging.

---

## Command line

```powershell
QuickLook.exe "C:\shots\DSC_0421.NEF"        # open a preview for one file
QuickLook.exe --settings                     # settings window
QuickLook.exe --plugins --install pack.qlpx
QuickLook.exe --disable pdf,office            # per-user
```

---

## Verify your download

`SHA256SUMS.txt` per release, SHA-256 sums in every note.

```powershell
Get-FileHash .\QuickLook-Enhanced-Setup-4.2.1.exe -Algorithm SHA256
```

---

## FAQ

<details><summary><b>Does it replace the default app?</b></summary>
No. It previews beside Explorer; double-clicking still opens whatever is associated with the file.
</details>

<details><summary><b>Fork or rebuild?</b></summary>
Fork of QuickLook 4.1.0 (GPL-3.0). Shell hook and core viewer descend from upstream; RAW/HEIC pipelines, archive and font previewers, low-RAM path and the plugin SDK are new.
</details>

<details><summary><b>Why is my CPU busy right after installing?</b></summary>
First run builds a format cache. It settles in about 20 seconds and only recalculates on file change.
</details>

<details><summary><b>Antivirus flags the installer?</b></summary>
A shell-extension installer is a standard heuristic target. Hashes in every release; allow and continue.
</details>

<details><summary><b>Network use?</b></summary>
None except cloud placeholder fetches and an optional update check. No telemetry.
</details>

<details><summary><b>Does previewing a file with macros run them?</b></summary>
No. Office previews render a static layout; macros only run when you open the file in Office.
</details>

<details><summary><b>Portable vs installer?</b></summary>
Portable works from a stick with local settings. The installer adds shell integration and can start with Windows; shell integration is the only difference you will notice.
</details>

<details><summary><b>Uninstall</b></summary>
*Settings → Apps → QuickLook — Enhanced.* Settings and plugins in `%APPDATA%\QuickLook` are offered for deletion.
</details>

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Space does nothing | Check the tray icon is running; Explorer restarts kill the hook — QuickLook relaunches itself, give it a second |
| RAW shows a grey box | The embedded thumbnail is missing; enable *full decode* for that format in Settings |
| PDF pages blank | Text layer missing and renderer blocked by a policy — check *Advanced → PDF engine* |
| Preview feels sluggish on a laptop | Enable *Low-RAM mode* and plug in; battery profile throttles by design |
| Cloud file shows as placeholder text | Connection issue — the retry button appears in the overlay |
| Plugin crash takes the app down | Settings → Plugins shows the faulting module; disable it and report |

---

## Roadmap

- [ ] Sequence/preview stacks for burst photos
- [ ] Optional subtitle rendering for video
- [ ] Signed plugin registry
- [x] Archive listing (4.2)
- [x] HEIC/AVIF (4.2)
- [x] Low-RAM mode (4.2.1)

---

## Building from source

```powershell
git clone https://github.com/OWNER/QuickLook-Enhanced
cd QuickLook-Enhanced
dotnet build QuickLook.csproj -c Release
```

.NET 8 SDK, Windows 10 SDK. Installer via Inno Setup 6 (`build\pack.ps1`).

---

## Credits & licence

* Upstream: **[QuickLook](https://github.com/QL-Win/QuickLook)** by QL-Win and contributors — GPL-3.0.
* Decoders: libheif, LibRaw, WebP, PDFium.
* New here: RAW pipeline, archive/font previewers, low-RAM mode, plugin SDK.
* Licence: **GPL-3.0**.

Community build. Fork bugs here; upstream regressions on vanilla 4.1.0 upstream.
