# CLI and style contract

## Arguments and validation

- Syntax: `WallPin.exe <ImagePath> [WallpaperStyle]`; one required file path, one optional style. No flags/parser framework, no special help switch currently. Windows argument quoting must preserve spaces, quotes, Unicode and literal backslashes. File path resolves through `Path.GetFullPath` against the working directory. Do not assume the executable directory is the base.
- Existing order: argument count (1–2), normalized absolute path and file existence, supported extension, style identifier; only then registry and wallpaper operations. Missing file wins over bad extension/style, bad extension wins over bad style. Directories are not files. File extension recognition does not verify image contents, availability of OS codecs or actual successful wallpaper decoding.
- Extension set (10): `.bmp`, `.gif`, `.heic`, `.heif`, `.jfif`, `.jpg`, `.jpeg`, `.png`, `.tif`, `.tiff`. Canonical lowercase with dot, HashSet with OrdinalIgnoreCase; current Main also passes OrdinalIgnoreCase to Enumerable.Contains. Do not add WebP/AVIF or infer compatibility from GDI+ without a scoped request and Windows verification. Keep help and both shell scripts in sync.
- StyleMapping is a Dictionary(Of String, WallpaperConfig) with OrdinalIgnoreCase, exactly 13 keys; named and numeric aliases equivalent in value, not required to be reference-identical. No trimming or permissive numeric parsing: ` fill`, `fill `, `010`, `3`, `-1` and unknown names are invalid. An omitted or empty second argument bypasses style lookup and leaves config Nothing. This is existing behavior, not a promise that empty strings must remain accepted in any future explicit contract change.
- `default` is a real key whose value is Nothing, meaning preserve the current system style, not Center or Fill. No registry style writes or COM SetPosition in that case, though current Main still opens the desktop registry key writable. Do not conflate an absent dictionary key with a present key mapping to Nothing.

| Numeric ID / Name | WallpaperStyle (REG_SZ) | TileWallpaper (REG_SZ) | COM position |
|---|---|---|---:|
| 0 / center | 0 | 0 | 0 |
| 1 / tile | 0 | 1 | 1 |
| 2 / stretch | 2 | 0 | 2 |
| 6 / fit | 6 | 0 | 3 |
| 10 / fill | 10 | 0 | 4 |
| 22 / span | 22 | 0 | 5 |
| default | unchanged | unchanged | no SetPosition |

`WallpaperConfig` is Friend NotInheritable, private default constructor, two Friend ReadOnly String fields. Its two-string constructor does not validate/normalize values. Conversion first checks exact style `0` and tile `1` => Tile. Then raw registry styles `0,1,2,6,10,22` => positions `0,1,2,3,4,5`; unknown or Nothing style => Center (0). Tile flag does not override other styles. Preserve these pure conversion semantics and tests independently from the narrower CLI grammar. A future validation change must explicitly reconcile the raw style fallback tests, not silently rewrite them.

## Exit codes and user presentation

| Code | Meaning |
|---:|---|
| 0 | Wallpaper operation completed |
| 1 | Missing required arguments (usage) |
| 2 | Too many arguments (usage; current text is `Too much arguments`) |
| 3 | Image file not found |
| 4 | Unsupported file extension |
| 5 | Invalid style (usage) |
| 6 | Desktop registry key could not be opened |
| Other | Actual HRESULT/Win32 error as applicable |

The normal successful path is silent. Errors normally show a standard MessageBox with application title, OK, Error icon, then exit. Usage lists examples, names/IDs/default and all extensions; no terminal banner, stdout progress or pause. Preserve observable text unless changing it deliberately with corresponding tests. See headless reference for alternate error reporting; raw path exceptions outside the centralized flow remain an open audit issue.
