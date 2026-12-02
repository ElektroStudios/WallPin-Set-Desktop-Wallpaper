# Testing and verification

## Current suite

| Class | TestMethod | DataRow | Estimated cases from attributes |
|---|---:|---:|---:|
| ProgramContractTests | 12 | 51 | 57 |
| WallpaperConfigTests | 7 | 36 | 38 |
| Win32InteropContractTests | 10 | 2 | 11 |
| ShellIntegrationContractTests | 9 | 10 | 14 |
| ProgramCommandLineTests | 12 | 27 | 34 |
| Total | 50 | 126 | 154 |

These are static counts, not runner discovery or execution results. 120 estimated offline and 34 Integration. MSTest 4.5.2. Preserve actual framework and test runner; no xUnit migration. ReflectionTestSupport loads the actual WallPin assembly and checks private members without InternalsVisibleTo. Keep fixtures and expected values independent; do not copy production methods into tests. Do not widen visibility simply to test an implementation detail. Avoid global state mutation and do not assume arbitrary test parallelism is safe.

## Meaningful assertions

- Verify lookup through the original HashSet.Contains and IDictionary.Contains/TryGetValue, not a copied collection or an assertion using an externally supplied case-insensitive comparer. Assert presence of `default` separately from its Nothing value. Check exact set membership/count and canonical spelling; duplicate checks on a HashSet itself are tautological. For script lists, detect duplicates before converting to sets.
- Preserve parameterized expected registry/COM combinations, including raw `1`, unknown values, invalid tile values, immutability and side-effect-free repeated conversion. Do not change Tile expected position to 0 to hide a failure. New test rows should use independent expected values, not calculations reusing the production conversion.
- Prefer MSTest 4 assertions (`Assert.AreSequenceEqual`, explicit `SequenceOrder.InAnyOrder` only for truly unordered data, `Assert.HasCount`, `Assert.Contains`/`DoesNotContain` where semantics match). Do not mechanically replace production Contains/TryGetValue assertions with framework membership comparers: the old false-positive coverage is worse than a style warning. Some IsTrue/IsFalse calls intentionally observe the production lookup. Justify analyzer exceptions narrowly. Preserve vtable order and expected signature semantics; metadata token ordering checks are not a substitute for the SDK ABI, native layout or ownership review.
- Test against the real project reference. `Shell Integration` BAT and icon assets copied to test output as `ShellIntegration/...` (PreserveNewest). Read as text, never execute. Keep file resolution robust and report missing fixtures. Avoid modifying live registry, wallpaper or Explorer to satisfy a test. Test headless error behavior via owned subprocess only after checking all cases fail before mutation. For risky negative/mutation tests, use mock boundaries or disposable VM, not the host. A failing assertion after mutation cannot undo it.
- Historical reports: initial 8 tests, expanded 153, then 154 after headless consistency test; 17 mutations detected by historical expanded suite (7 original misses plus 10 additional, including BAT). Historical 120 offline cases passed in temporary .NET 8/Linux harness, net48 reference compilation reported, 34 Windows integration cases not executed there. The initial chat also explicitly reported no build/run. These are historical claims, not independently reproduced results. Current static suite matches the later structure; do not claim verified mutation scores or actual Windows pass counts.

## Windows verification (only when allowed)

Use a current VS/MSBuild with .NET Framework 4.8 Developer Pack and .slnx support. From repo root, after inspecting safety of tests, start with offline suite. Use PowerShell 5.1 and inspect TRX rather than claiming success from exit code alone. No automated app launch/registry scripts. Example commands (not executed during skill creation):

```powershell
$solution = 'Source\WallPin.slnx'
$testProject = 'Source\WallPin.Tests\WallPin.Tests.vbproj'
nuget restore $solution
if ($LASTEXITCODE -ne 0) { throw 'NuGet restore failed.' }
msbuild $solution /p:Configuration=Release /maxcpucount
if ($LASTEXITCODE -ne 0) { throw 'Build failed.' }
$results = Join-Path ([System.IO.Path]::GetTempPath()) ('WallPin-Tests-' + [Guid]::NewGuid().ToString('N'))
dotnet test $testProject -c Release --no-build --filter 'TestCategory!=Integration' --results-directory $results --logger 'trx;LogFileName=offline.trx'
$testExitCode = $LASTEXITCODE
$trx = Join-Path $results 'offline.trx'
if (-not (Test-Path -LiteralPath $trx -PathType Leaf)) { throw 'No TRX was produced.' }
[xml]$report = Get-Content -LiteralPath $trx -Raw
$report.TestRun.ResultSummary.Counters | Format-List
if ($testExitCode -ne 0) { throw 'Tests failed.' }
```

Run full suite without the filter only after verifying safe validation paths, preferably in an isolated Windows VM; use another TRX filename. Report discovered/executed/passed/failed/skipped/inconclusive/aborted and filter. A filtered run is not the full suite. Use native x86/x64 metadata/layout checks for interop tasks, and explicit authorized VM validation for real OS behavior. If no compatible build environment or explicit static-only request, do static verification only and report limitation. A Linux harness is not native Windows verification. `run-tests.cmd` delegates to dotnet test and forwards arguments/exit code, no interactive pause; retain scriptability.
