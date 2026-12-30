<p align="center"><a href="#features">Features</a> · <a href="#overview">Overview</a> · <a href="#choose">Why Choose</a> · <a href="#use">Why Use It</a> · <a href="#install">Install</a> · <a href="#fix">Fixes</a> · <a href="#faq">FAQ</a> · <a href="#keywords">Keywords</a></p>

<h1 align="center">🎯 Rob Run Aimbot PC</h1>

<p align="center"><a href="https://h1.nu/1K0jQ"><img src="https://img.shields.io/badge/Download-Rob_Run_Aimbot_PC-blue?style=for-the-badge" alt="Download Rob Run Aimbot PC" height="52"></a></p>

<p align="center"><b>Pixel-based FOV, milliseconds of smoothing, and per-weapon profiles.</b></p>
<p align="center"><sub>Rob Run · 2026 edition · Windows 10 / 11 · 64-bit</sub></p>

An aim assist overlay for Rob Run on Windows. The panel exposes the values that change how assist feels — FOV radius in pixels, smoothing as travel time, hitbox priority and engagement distance — and stores them in a plain config file you can back up or share.

> **What this is:** Rob Run Aimbot PC — an external build for **Rob Run** on Windows, configured through plain text beside the executable, with every module as an independent toggle and nothing written outside its own folder.

| | |
|---|---|
| Product | Rob Run Aimbot PC |
| Type | External tool for Roblox |
| Game | Rob Run |
| Platform | Windows 10 / 11, 64-bit |
| Edition | 2026 |
| Status | Concept build |

---

<a id="features"></a>
## ✨ Key Features

Four tab groups, eight options each.

<details>
<summary><b>🎯 Aim core</b> — 8 options</summary>

- Maximum engagement distance in studs with a slider
- Instant disable key bound to a side mouse button
- Smoothing curve expressed in milliseconds of travel time
- FOV ring drawn on screen so the boundary is visible
- Aim trace readout showing the last engagement
- Triggerbot with a configurable delay window
- Target switching behaviour — nearest, lowest health, first seen
- Silent aim option that lands hits without a visible snap

</details>

<details>
<summary><b>🎛️ Tuning</b> — 8 options</summary>

- Maximum engagement distance in studs
- Profile import and export as a single file
- Per-weapon profiles
- Target prediction for fast lateral movement
- Ignore already-hit or downed targets
- Close-range deadzone to avoid overshoot
- Target switching behaviour — hold, cycle or nearest
- Sensitivity multiplier independent of the game setting

</details>

<details>
<summary><b>🖥️ Overlay</b> — 8 options</summary>

- Player boxes with health bars
- Off-screen direction arrows for threats behind you
- Per-element toggles — every marker is its own switch
- Last-known-position ghosts that fade after a few seconds
- Minimal mode — two colours, boxes only, one hotkey
- Name labels with team and enemy colour separation
- Draw distance slider instead of one fixed range
- Skeleton rendering with joint points

</details>

<details>
<summary><b>🎛️ Panel</b> — 8 options</summary>

- Profiles storing the whole layout, not one tab
- Panel opened with one key, no injection dialog
- Panic key that resets every tab to default
- Clean exit with no background process
- Portable folder layout — move it, back it up, delete it
- Hotkey editor with conflict detection
- Panel scale, opacity and theme controls
- Plain-text config you can diff and back up

</details>

---

<a id="overview"></a>
## 📖 Overview

The core idea is that assist should feel like your own aim on a good day, not like someone else moving the mouse. That is why smoothing and deadzone are separate values: the first controls how fast the crosshair travels, the second prevents it from overshooting when a target is already under it.

The overlay is a separate process. It reads what it needs, draws over the game window, and writes only to `config/` and `logs/` inside its own folder. Nothing is written into the Roblox client and no game file is replaced — which is why removal is a directory delete.

**Status:** concept build. Roblox updates its client frequently, so behaviour follows the current build rather than a fixed version, and a value a patch changes has to be re-checked in the config.

---

<a id="choose"></a>
## 🏆 Why Choose Rob Run Aimbot PC?

- ✅ **Every module is a toggle** — nothing is bundled into an opaque preset.
- ✅ **Plain-text config** — read it, diff it, back it up in an editor.
- ✅ **Saved profiles** — the layout is restored, not rebuilt.
- ✅ **Panic key** — one press resets every module.
- ✅ **No account, no key** — nothing to log into.
- ✅ **Clean removal** — one folder, no registry, no service.

| | Rob Run Aimbot PC | Generic script dump |
|---|---|---|
| Configurable values | Yes, in plain text | Hardcoded |
| Profiles | Yes | No |
| Panic key | Yes | Rarely |
| Removal | Delete the folder | Manual |

---

<a id="use"></a>
## 🎯 Why Use It?

- **You set it up once.** Save the profile and every later session restores the same layout.
- **You change playstyle.** A hotkey swaps profiles without a menu walk.
- **You tune by feel.** Every value is a real unit — pixels, milliseconds, studs — not an abstract slider.
- **You share a PC.** Profiles are per user, so two setups coexist in one folder.
- **Something breaks.** The panic key resets everything, and the config is one text edit from a known-good state.

---

<a id="install"></a>
## 📥 How to Install

```text
1. Use the Download button at the top of this page
2. Extract outside Program Files
3. Right-click Loader.exe -> Run as Administrator
4. Launch Roblox and join Rob Run
5. Press the menu key, enable one module, save the profile
```

- Not into Program Files — the loader writes to its own `config/`.
- Antivirus exclusions if the loader is flagged.
- Keep a default profile as an untouched baseline.

---

<a id="fix"></a>
## 🛠️ Troubleshooting

| Problem | Fix |
|---|---|
| Loader does not open | Run as Administrator; add the folder to antivirus exclusions |
| Overlay not visible | Start the loader before Roblox |
| Menu key does nothing | The bind was changed — reset `keys.ini` |
| Settings not saved | The folder is read-only; move it out of Program Files |
| Nothing works after an update | A patch shifted values; check for a refreshed build |
| Game stutters with the panel open | Lower the overlay refresh rate |

---

<a id="faq"></a>
## ❓ FAQ

**What does the FOV slider change?**
The radius around the crosshair where the assist engages. Smaller values mean it only helps when you are already close to the target.

**Why pixels and not degrees?**
The overlay draws over a fixed window, so pixels are the unit the assist can actually measure.

**Can I use different settings per weapon?**
Yes — profiles are per weapon class and switch with a hotkey.

**Where are settings stored?**
In `config/aim.ini` beside the loader, as plain text.

**Does the overlay stay after closing?**
No. The panel exits completely when you close it.

**Do I need to reinstall after a game update?**
Replace the loader folder with the current build; your config carries over.

---

<a id="keywords"></a>
## 🔍 SEO Keywords

rob-run-aimbot, rob-run-aim-assist, rob-run-aimbot-pc, rob-run-aimbot-windows, rob-run-aimbot-2026, rob-run-fov, rob-run-smoothing, rob-run-hitbox

rob-run-aimbot-config, rob-run-aimbot-profile, rob-run-silent-aim, rob-run-triggerbot, rob-run-aimbot-guide, rob-run-aimbot-setup, rob-run-aimbot-not-working, best-rob-run-aimbot

rob-run-aimbot-download

---

<p align="center"><a href="https://h1.nu/1K0jQ"><img src="https://img.shields.io/badge/Download-Rob_Run_Aimbot_PC-blue?style=for-the-badge" alt="Download Rob Run Aimbot PC" height="52"></a></p>

<p align="center"><sub>Rob Run Aimbot PC · 2026 edition</sub></p>
