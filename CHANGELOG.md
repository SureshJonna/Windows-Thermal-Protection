# Changelog

## v1.0 (2026-12-06)
- Bundled thermal guard, UXTU 80 °C cap, and silent startup registration into a single portable tool (`Windows_Thermal_Protection.vbs` + `Windows_Thermal_Protection.ps1`).
- Removed all hardcoded folder paths (uses `$PSScriptRoot` and auto-detection for UXTU and `nvidia-smi`).
