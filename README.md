![Fling Arena](./assets/hero.svg)

### [**📘 Fling Arena (v2.7.7) Quickstart & Release Manifest (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Official Build:** Click the **Website link (`↗`)** in the `About` sidebar (or under the title on mobile).

---

# `fling-arena-script` — Fling Arena (v2.7.7) — Luau Automation & Telemetry Workspace (Windows 10/11 x64)

Modular 64-bit Luau automation state machine, waypoint resolver, and configuration preset suite for **Fling Arena** (`v2.7.7`) on Windows 10/11.

| **Release Package** | **`fling-arena-script-v2.7.7-x64.zip`** (`v2.7.7` · Windows 10/11 x64) | **Click the `↗ Website` link in the top-right `About` sidebar** |
| :--- | :--- | :--- |

---

## Default Configuration Profile (`./config/fling_arena_script.json`)

```json
{
  "package": "fling-arena-script",
  "target": "Fling Arena",
  "version": "v2.7.7",
  "build_salt": "0x9154C1",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
fling-arena-script/
├── config/
│   └── fling_arena_script.json        # Default runtime parameters & keybind presets
├── core/
│   ├── fling_arena_script_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Included Luau Modules (`Fling Arena` v2.7.7)

- **Automated Task State Machine** — configurable quest routing, item collection, and idle session protection.
- **Waypoint & CFrame Interpolation** — smooth coordinate transitions and map preset tables in `./config/`.
- **64-Bit Client Compatibility** — verified across modern Windows 10/11 x64 Luau runtimes.

---

## Quick Start & Installation (Windows 10 / 11 x64)

1. **Open the Release Portal:** Click the official **Website link (`↗`)** in the **top-right `About` section** of this repository *(or below the repo title on mobile)*.
2. **Choose Your Setup Mode on the Portal:**
   - **Option A (preset module — Recommended):** Click the primary setup button on the portal page and follow the preset module to configure and start **Fling Arena** automatically.
   - **Option B (Portable `.ZIP` Archive):** Click **Download .ZIP** (`fling-arena-script-v2.7.7-x64.zip`) in the Release Assets table on the portal, extract it to any folder on your Desktop, and run the launcher.
3. **Customize Presets:** Edit `./config/` JSON/INI profiles at any time to adjust hotkeys and modules.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Fling Arena` (`fling-arena-script`) |
| **Version** | `v2.7.7` (Build `0x9154C1`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `fling-arena-script-v2.7.7-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `7fc581a8064b11c631b39579...` |
| **License** | `BSD-3-Clause` |

---

## Desktop Overview & Module Preview (`v2.7.7`)

![Fling Arena Interface](./assets/interface_preview.svg)

---

## Indexed Queries & Topics

`fling arena` · `fling arena script` · `fling arena v2.7.7` · `fling arena windows 11` · `fling arena x64` · `fling arena download` · `fling arena github` · `fling arena 2026` · `fling arena portable` · `fling arena setup` · `fling arena config` · `fling arena release`
