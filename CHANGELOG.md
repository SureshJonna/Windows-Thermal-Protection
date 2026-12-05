# Changelog

## v3.1 (2026-12-06)
- Added a friendly pre-UAC **Yes/No** prompt explaining why Administrator permission is needed, plus a clear notice if UAC is declined (`v3.1/Windows_Thermal_Protection_v3.1.vbs`).

## v3.0 (2026-12-06)
- Added automatic **UXTU + PawnIO** setup option on AMD Ryzen PCs (`v3/Windows_Thermal_Protection_v3.vbs`) with a guided fallback pop-up if manual/Admin steps are needed.
- Added **Credits & Third-Party Tools** section acknowledging **JamesCJ60** (UXTU) and **namazso** (PawnIO).

## v2.0 (2026-12-06)
- Added optional, interactive **Yes/No UXTU auto-installer** (`v2/Windows_Thermal_Protection_v2.vbs`) for AMD Ryzen PCs, clearly explaining the benefit of UXTU + Windows Thermal Protection together and the Windows-only alternative if skipped.
- Graceful offline/error fallback: if UXTU download fails or is skipped, Windows Thermal Protection still runs automatically.
- Organized versions into `v1/` and `v2/` subfolders.

## v1.0 (2026-12-06)
- Bundled thermal guard, optional UXTU 80 °C cap, and silent startup registration into a single standalone file (`v1/Windows_Thermal_Protection_v1.vbs`) with zero hardcoded paths.
