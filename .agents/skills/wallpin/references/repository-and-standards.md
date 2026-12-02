# Repository baseline and conventions

## Inspected snapshot

- Repository: https://github.com/ElektroStudios/WallPin-Set-Desktop-Wallpaper ; branch `main`, commit `003dca1e88a546e34a215a19f403420b0f5208fa` (51 commit messages inspected, including full bodies; patches inspected for the style fix and expanded tests).
- Local supplied source archive matches the selected remote revision for all 17 VB files and 16 other checked project, solution, script, documentation, configuration and CI files (Git blob SHA-1 after CRLF-to-LF normalization). No claim that every repository blob was checked. The supplied archive also contains a local CLAUDE.md; do not overwrite the owner's universal routing file. Physical clone failed because the sandbox could not resolve github.com; use the verified archive and read-only GitHub history as evidence. Installer source archive mentioned in history is absent from the supplied source archive; do not claim installer validation.
- Version 1.2.0.0 (AssemblyVersion and AssemblyFileVersion); `Docs/CHANGELOG.md` v1.2 records the Tile fix. v1.1 introduced named/default styles, additional extensions, icons, COM-first wallpaper application and CommandStateSync.
- `Source/WallPin.slnx` is the primary solution. `Source/WallPin/WallPin.vbproj` is classic VB MSBuild, net48, WinExe, assembly WallPin, empty RootNamespace, StartupObject Program, WindowsFormsWithCustomSubMain, AnyCPU/Prefer32Bit=false. Debug/Release outputs are `bin/AnyCPU/Debug/` and `bin/AnyCPU/Release/`. Register new source and shipped assets explicitly in the classic project. Keep the manifest asInvoker, uiAccess=false, longPathAware=true (dpiAware=false); no automatic elevation.
- `Source/WallPin.Tests/WallPin.Tests.vbproj` is SDK-style net48 with a real ProjectReference to WallPin, assembly/root namespace WallPin.Tests, AnyCPU/Prefer32Bit=false. MSTest.TestAdapter and MSTest.TestFramework 4.5.2, Microsoft.NET.Test.Sdk 18.11.0. Also retain standalone `Source/WallPin.Tests/WallPin.Tests.sln`, `run-tests.cmd`, and README. No packages.config or direct System.Resources.Extensions in either project. Main app has no PackageReference; framework references System, System.Drawing and System.Windows.Forms. Sonar passes GenerateResourceUsePreserializedResources=false. Do not import stale dependencies or upgrade MSTest as an incidental task.
- Main project Option Strict/Explicit On, Option Compare Binary, Option Infer On; hand-written production files inherit these settings unless stated locally. Tests explicitly use Strict/Explicit On and Infer Off. New/changed code follows the complete owner conventions; do not reformat the entire project. Nine production VB files use UTF-8 BOM CRLF and eight test VB files UTF-8 without BOM CRLF. Preserve the relevant file/folder policy, generated resources and designer boundaries. Preserve Spanish menu strings and their actual batch encoding; do not impose English on deliberate localization.

## Architecture

| Path | Responsibility |
|---|---|
| `Source/WallPin/Program.vb` | Private extension/style collections, positional argument validation, registry update, long-path staging, COM activation and SPI fallback, usage/error termination. |
| `WallpaperConfig.vb` | Immutable registry value pair and conversion to COM positioning. |
| `Win32/IDesktopWallpaper.vb`, `CDesktopWallpaper.vb` | Native COM contracts and activation; not arbitrary managed interfaces. |
| `Win32/NativeMethods.vb`, `Constants.vb` | Unicode SystemParametersInfo declaration, flags and MAX_PATH. |
| `Shell Integration/` | Core installer, localized English/Spanish wrappers, restoration script, icon assets. |
| `Source/WallPin.Tests/` | Reflection contracts, static script parsing, real validation-failing subprocesses, helpers and documentation. |

WallPin is a short-lived Windows command-line utility without a console window or a persistent main form. It is not a wallpaper daemon, image editor or a WinForms control library. Do not add a banner, progress UI, pause, designer changes or service unless requested. Project-specific behavior takes precedence over generic console/WinForms defaults.
