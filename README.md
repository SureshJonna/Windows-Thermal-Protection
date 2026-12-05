# Windows Thermal Protection Tool

**Automated thermal protection for Windows 10/11 PCs (desktops, laptops, and Windows tablets) that prevents overheating and unexpected shutdowns—while keeping your active AI and work apps running.**

- **Author:** Suresh Jonnalagadda
- **Platform:** Windows 10 / Windows 11 (64-bit)
- **Tested On:** Windows 11 Pro (64-bit), **AMD Ryzen** processor + **NVIDIA GeForce GTX 1650** GPU (with UXTU for Ryzen 80 °C hardware cap)
- **License:** All Rights Reserved (Personal Use Only)

---

## Who This Tool Is For (and Who It Is Not For)
- **Who it IS for:**
  - Windows 10/11 PC users (laptops, desktops, and Windows tablets—especially **AMD Ryzen + NVIDIA** systems) whose PC overheats or suddenly shuts down under heavy load.
  - Users running **local AI tools, coding, or video/rendering workloads** who want automatic cooling without closing or slowing down their main AI/work apps.
  - Anyone who wants **one-click, set-and-forget protection** without needing to manually monitor temperatures.
- **Who it is NOT for:**
  - **macOS or Linux** users.
  - **Intel-only or AMD-GPU-only** systems (not tested on those).
  - PCs with **physical cooling damage** (broken fans, clogged vents, or dried thermal paste).
---

## Tested Hardware & Compatibility
Please check this before downloading so you know whether it fits your system:
- **Tested & Verified On:** Windows 11 Pro with **AMD Ryzen CPU** + **NVIDIA GPU** (and optional **UXTU**).
- **General Windows 10/11 PCs (Desktops / Laptops / Tablets):** The core Windows Thermal Guard (ACPI thermal zone monitoring + automatic 60% CPU throttling + background app cleanup) uses built-in Windows tools (`powercfg`, `WMI`).
- **What Is Hardware-Specific:**
  - **UXTU 80 °C hardware cap (`--tctl-temp=80`)** is for **AMD Ryzen** processors only (automatically skipped if UXTU is not installed).
  - **GPU temperature reading (`nvidia-smi`)** is for **NVIDIA** GPUs only (automatically skipped if no NVIDIA GPU/driver is present).
- **Not Tested / Not Supported:**
  - Not tested on **Intel-only** or **AMD-GPU-only** systems.
  - Does **not** work on **macOS** or **Linux**.
  - Does **not** fix hardware cooling failures (broken fans, dried thermal paste, or blocked vents).

---

## Background & What Problem This Tool Fixes
During heavy workloads (local AI models, video processing, or aggressive background updaters), a Windows PC's CPU and GPU temperatures can spike past **80–95 °C**, causing severe thermal throttling or **sudden unexpected shutdowns and Blue Screen of Death (BSOD) crashes** right in the middle of work.

**Windows Thermal Protection** was built to stop those thermal crashes automatically without killing your important work or AI apps:
1. **Optional Ryzen 80 °C Cap (UXTU):** If **Universal x86 Tuning Utility (UXTU)** is installed (or placed in a `UXTU\` subfolder), it applies `--tctl-temp=80` at startup.
2. **Continuous Sensor Guard:** Checks Windows ACPI thermal sensors and NVIDIA GPU temperatures every **30 seconds**.
3. **Emergency Cooling Mode (≥ 80 °C):** Switches to the **Balanced** power plan, caps max CPU to **60%** (55% on battery), closes safe background clutter (e.g., Discord, Spotify, OneDrive, Teams, Steam, qBittorrent), lowers CPU priority on heavy non-AI hogs (while protecting AI/work apps), and shows a tray alert.
4. **Automatic Recovery (≤ 68 °C):** Restores normal **Balanced** CPU speed (100% AC / 90% battery) once the PC cools down.

### UXTU vs. Windows Thermal Protection (Why Both Together Are Best)
- **Windows Thermal Protection alone (No UXTU needed):** Works out of the box on any Windows 10/11 PC. Watches temperatures every 30 seconds and caps Windows CPU power to 60% + closes background clutter at ≥ 80 °C.
- **UXTU + Windows Thermal Protection together (Recommended for AMD Ryzen):** UXTU adds a **hardware-level 80 °C temperature limit** directly on the AMD Ryzen processor, keeping temperatures smoother *before* Windows even needs to throttle to 60%—while Windows Thermal Protection acts as a backup safety net.
- In **v3.1**, if UXTU or PawnIO is not installed on an AMD Ryzen PC, a **Yes/No pop-up** explains this choice and lets you auto-download UXTU with one click—or click **No** to use Windows Thermal Protection alone.
---

## How It Works

```mermaid
flowchart TD
    A["Double-click Windows_Thermal_Protection.vbs"] --> B["Registers & starts silent logon task"]
    B --> C["Applies UXTU 80 C cap (if AMD Ryzen + UXTU present)"]
    C --> D["Checks CPU + NVIDIA GPU temps every 30s"]
    D -- "Temp >= 80 C" --> E["Cap CPU to 60%, close background clutter, alert user"]
    D -- "Temp <= 68 C" --> F["Restore 100% AC / 90% DC Balanced mode"]
    E --> D
    F --> D
```

---

## How to Use
**No installation required** — it is a standalone `.exe` file. Just double-click once and it keeps protecting your PC in the background.
1. Download **`Windows_Thermal_Protection_v4.2.zip`** from the **[Releases](https://github.com/SureshJonna/Windows-Thermal-Protection-Tool/releases)** page and extract **`Windows_Thermal_Protection_v4.2.exe`**.
2. *(Optional, for AMD Ryzen 80 °C hardware cap)* On first run on an AMD Ryzen PC, the tool checks if **[Universal x86 Tuning Utility (UXTU)](https://amdaputuningutility.com/)** and **PawnIO** are already installed—if they are, it shows a confirmation and **Next >** button; if missing, you can click **Yes** to auto-download or **No** to use Windows Thermal Protection alone.
3. Double-click **`Windows_Thermal_Protection_v4.2.exe`** and click **Yes** on the Administrator (UAC) prompt. A top-most loading splash screen with a progress bar appears while protection initializes.
4. The **Live Thermal Dashboard** opens confirming *"Your PC is being protected from heating"*, showing live temperatures (`°C`), Normal vs. Cooling status, Power Plan & CPU Max Speed %, UXTU/PawnIO status, Startup Task status, and recent logs. You can close the dashboard at any time—protection keeps running silently in the background.

---

## Edge Cases & Limitations
- **Zero hardcoded paths:** Uses `$PSScriptRoot`, so it works from any folder on any Windows 10/11 PC.
- **Protected AI & work apps:** Processes such as `ollama`, `python`, `node`, `LM Studio`, `AnythingLLM`, `Claude`, `ChatGPT`, `Topaz`, and `ProcessLasso` are never closed or throttled.
- **No UXTU or NVIDIA GPU:** If UXTU or `nvidia-smi` is missing, the tool skips them cleanly and continues protecting via Windows power-plan throttling and ACPI sensors.
- **Custom OEM power plans:** Falls back to `SCHEME_CURRENT` if the standard Balanced power plan GUID is hidden by the PC manufacturer.
- **Duplicate monitor protection:** Re-running the tool automatically stops any older background monitor instance before starting a fresh one.
- **Requires Administrator rights:** Needed to modify Windows power plans (`powercfg`) and register the logon Task Scheduler job.

---

## What Happens After You Run It (Background Task & Startup)
- **You only need to run it once:** You do **not** need to double-click the file every time you turn on your PC.
- **No Windows Service is installed:** It does **not** create a permanent Windows Service. Instead, it registers a lightweight **Windows Task Scheduler** task named **`Windows-Thermal-Protection`** that starts silently when you sign in (`AtLogOn`) and checks temperatures every 30 seconds.
- **How to stop or remove it anytime:** Open **Task Scheduler**, right-click **`Windows-Thermal-Protection`**, and choose **Disable** or **Delete**.
---

## Dependencies, Download Links & Alternatives
Nothing extra is required to run the core Windows Thermal Guard, but optional tools unlock extra hardware-level protection:

| Dependency | Required? | Download Link | What Happens If Not Installed (Alternative) |
| :--- | :--- | :--- | :--- |
| **Universal x86 Tuning Utility (UXTU)** | Optional *(AMD Ryzen only)* | [UXTU Releases (GitHub)](https://github.com/JamesCJ60/Universal-x86-Tuning-Utility/releases) | Skipped automatically. The tool still protects your PC using **Windows Power-Plan throttling** (caps CPU to 60% and closes background clutter at ≥ 80 °C). |
| **PawnIO Driver** | Optional *(only if UXTU prompts for it)* | [PawnIO Setup (GitHub)](https://github.com/namazso/PawnIO.Setup/releases) | UXTU cannot apply Ryzen hardware limits; the tool falls back to **Windows Power-Plan throttling** automatically. |
| **NVIDIA Graphics Driver (`nvidia-smi`)** | Optional *(NVIDIA GPUs only)* | [NVIDIA Driver Downloads](https://www.nvidia.com/Download/index.aspx) | Skipped automatically. The tool monitors **Windows ACPI CPU thermal sensors** instead. |
| **PowerShell, `wscript`, `powercfg`, Task Scheduler** | Built-in *(Windows 10/11)* | Already included in Windows | No installation needed. |

---

## Credits & Third-Party Tools
- **Windows Thermal Protection** — Created by **Suresh Jonnalagadda**
- **Universal x86 Tuning Utility (UXTU)** — Created by **[JamesCJ60](https://github.com/JamesCJ60/Universal-x86-Tuning-Utility)**
- **PawnIO Driver** — Created by **[namazso](https://github.com/namazso/PawnIO.Setup)**
