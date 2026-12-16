<div align="center">

<img src="Nebula-banner.png" alt="Nebula Client" width="820">

# Nebula Client

**A clean, space-themed rebrand of Anubis Client for Minecraft 1.21.11 (Fabric).**

![Minecraft](https://img.shields.io/badge/Minecraft-1.21.11-green?style=flat-square)
![Loader](https://img.shields.io/badge/Mod%20Loader-Fabric-blue?style=flat-square)
![Java](https://img.shields.io/badge/Java-21%2B-orange?style=flat-square)
![License](https://img.shields.io/badge/License-GPL--3.0-lightgrey?style=flat-square)

[Download latest release](https://github.com/m1na51/Nebula-client/releases/latest) · [Report an issue](https://github.com/m1na51/Nebula-client/issues)

</div>

---

## Screenshots

| Main menu | Loading screen |
|:---:|:---:|
| ![Main menu](menu.png) | ![Loading screen](loading.png) |

| In-game HUD | ClickGUI |
|:---:|:---:|
| ![HUD](hud.png) | ![ClickGUI](clickgui.png) |

> Tip: put the four screenshot files (`menu.png`, `loading.png`, `hud.png`, `clickgui.png`) in the repository root to display them here.

---

## What's new

- **New identity** — all visible `Anubis` text became `Nebula`, including the Mod Menu name (`Nebula (1.21.11)`).
- **Custom logo** — a ringed swirl planet with sparkles, in purple/cyan, used on the menu, loading screen, HUD and window icons.
- **Space main menu** — the 3D desert was replaced by a deep-space nebula with parallax star layers and a refined glass button style (no gold/yellow accents).
- **Loading screen** — same layout, recolored to the Nebula palette and using the new logo.
- **Cleaner experience** — no credits popup, Discord invites, Discord Rich Presence, DonutBets feed, or tamper checks/banners.
- **Themed icons** — Egyptian eye/ankh/scarab marks used by target ESP, HUD glyphs and menus were replaced with the Nebula star/planet glyph.

Internal identifiers (`net/anubis` packages, `anubisplus` mod ID, mixin and config keys) are intentionally unchanged so the mod stays compatible with existing configs and addons.

---

## Download

| File | Minecraft | Java | Status |
|---|---|---|---|
| `Nebula Client 1.0.jar` | 1.21.11 | 21+ | Stable — recommended |
| `Nebula Client 26.3 TEST.jar` | 26.3 | 25+ | Experimental remap, may crash |
| `Nebula Client 1.0 (stara).jar` | 1.21.11 | 21+ | Previous build (backup) |

Always get the newest JAR from [Releases](https://github.com/m1na51/Nebula-client/releases/latest).

---

## Installation

1. Install **Fabric Loader** for Minecraft **1.21.11**.
2. Download `Nebula Client 1.0.jar` from Releases.
3. Copy it into `.minecraft/mods` (Windows: `%appdata%\.minecraft\mods`).
4. Remove the old `Anubis Client ...jar` — both use the same mod ID (`anubisplus`).
5. Fabric API modules are already bundled inside `META-INF/jars/`, so no separate Fabric API download is needed.

---

## Notes

- The JAR is **unsigned** (the original signature was removed), so some antivirus tools may flag it. Add an exception if needed.
- The Eye-of-Ender marker can be restyled with the optional `Nebula-Icon-ResourcePack.zip` released alongside the mod.
- This is a fan rebrand, not affiliated with the original author.

## License

GPL-3.0-only. See [`LICENSE_anubis`](LICENSE_anubis). Original client © 4ldenz; rebrand and artwork by m1na51.
