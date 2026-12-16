# Nebula Client

Rebranded copy of Anubis Client. The original Anubis JAR is not included.

## Downloads / Versions

| File | Minecraft | Java | Status |
|---|---|---|---|
| `Nebula Client 1.0.jar` | 1.21.11 | 21+ | Stable, recommended |
| `Nebula Client 26.3 TEST.jar` | 26.3 | 25+ | Experimental remap, may crash |
| `Nebula Client 26.3.jar` | 26.3 | 25+ | Metadata-only label, does NOT work |

## Installation

1. Install **Fabric Loader** for the matching Minecraft version.
2. Download a release JAR from the Releases page.
3. Put it in `%appdata%\.minecraft\mods` (Windows) or `~/.minecraft/mods`.
4. Remove the old `Anubis Client ...jar` from `mods` — both use the same mod ID (`anubisplus`).
5. Do not run both Nebula JARs at the same time.

The required Fabric API modules are bundled inside `META-INF/jars/`.

## Notes

- The JAR is unsigned (original signature removed), so some antivirus tools may flag it. Add an exception if needed.
- Internal identifiers (`net/anubis` packages, `anubisplus` mod ID, mixin/config keys) are intentionally unchanged for compatibility.
- Mod name shown in Mod Menu: `Nebula (1.21.11)` / `Nebula (26.3 TEST)`.

## License

GPL-3.0-only. See `LICENSE_anubis`.
