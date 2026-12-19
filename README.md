![Flame Story · CoopHub](docs/cover.png)

<div align="center">

<a href="https://github.com/k4d3in0sl4v/FlameStory-COOP">COOP</a> &nbsp; / &nbsp; <b>CoopHub</b> &nbsp; / &nbsp; <a href="https://github.com/k4d3in0sl4v/FlameStory-CoopSave">CoopSave</a> &nbsp; / &nbsp; <a href="https://github.com/k4d3in0sl4v/FlameStory-CoopChaos">CoopChaos</a>

</div>

# Flame Story · CoopHub

Manage saves, share map waypoints and control chaos effects from one in-game menu.

**[Download all four mods](https://github.com/k4d3in0sl4v/FlameStory-COOP/raw/refs/heads/main/downloads/FlameStory-Suite-0.3.zip)** &nbsp; · &nbsp; [CoopHub only](https://github.com/k4d3in0sl4v/FlameStory-CoopHub/raw/refs/heads/main/downloads/FlameStory-CoopHub.zip) &nbsp; · &nbsp; [Checksums](downloads/SHA256SUMS.txt)

> **Compatibility** · Windows x86 · Flame Story 1.7 · SA:COOP 0.3.5 · Protocol 67

## Installation

For a first installation, choose **Download all four mods**. Use the individual ZIP to update this component. The menu requires MoonLoader with Lua 5.1 and all three modules installed together — CoopHub, CoopSave and CoopChaos.

Close the game, back up the files you’ll replace and extract the ZIP into the folder containing `gta-sa.exe` on every PC.

## Default controls

| Key | Action |
| --- | --- |
| `Insert` | Open or close CoopHub |
| `F6` | Open the save menu |
| `F10` | Open the chaos controls |
| `F9` | Open the SA:COOP network menu |

You can rebind the keys. Existing settings take precedence over these defaults.

## If the menu won’t open

Check `moonloader/moonloader.log` to see whether CoopHub loaded. Confirm that both `coopSave.dll` and `coopChaos.dll` are in `moonloader/lib/`. The `CoopHub/` subfolder should contain `Waypoint.lua`, `SavePoint.lua` and `Chaos.lua`.

---

[Game files](install/) · [Lua scripts](install/moonloader/) · [Original release archive](archive/)
