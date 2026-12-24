# Reacharound for Horizon

Place blocks past the edge you stand on, like in Bedrock Edition.

This is an unofficial port of the Fabric mod **[Reacharound](https://modrinth.com/mod/reacharound)** by **spAnser** to [Horizon](https://playhorizon.dev), the Rust rewrite of Minecraft: Java Edition. The idea, the design and the original code are theirs. They don't make, endorse or support this port, so please report problems with it [here](https://github.com/ItsTheLemon/horizon-reacharound/issues) and not to them.

| The original mod | |
| --- | --- |
| Download (Fabric) | <https://modrinth.com/mod/reacharound> |
| Source code | <https://github.com/spAnser/reacharound> |

![The outline past the edge](screenshots/edge.jpg)

> **Multiplayer:** Placement helpers can be against a server's rules or set off its anticheat. Check the rules first. It is off until you turn it on.

## What it does

- **Bridge without leaning over the edge.** Stand at the edge, look down, and the next block goes in front of or below you.
- **A 3D outline** shows where the block will go. A 2D marker at the crosshair can be used too.
- **Works with either hand**, sideways, straight down, or both.

## How to use it

**Turn it on first**: **Options > Mods > Reacharound > Config**, then *Enabled*. You can also bind the *toggle* key.

## Screenshots

All taken in game with this port.

| ![The block after one click](screenshots/placed.jpg) |
| --- |
| The block after one click |
| ![The settings screen](screenshots/config.jpg) |
| The settings screen |

## Good to know

- The original starts turned on. This port starts turned off, because some servers don't allow it.

## Install

You need **Horizon Nightly 2026-12-24 (`ee172b7`) for Minecraft 26.4.1**. The mod hooks into the game's own code, so each release works on the exact Horizon build it names.

1. Download `reacharound-1.4.2.hmod` from the [latest release](https://github.com/ItsTheLemon/horizon-reacharound/releases/latest).
2. Put it in the `horizon-native-mods` folder of your instance and turn it on in the Horizon launcher.
3. Start the game. The launcher builds the mod and asks you to allow native code. Native mods run with your user rights, so only allow ones you trust. All the source is here to read.

To build it from this folder: `horizon-launcher native-build path/to/horizon-reacharound`

## Credits and licence

- **Reacharound** by spAnser, CC-BY-NC-SA-3.0. The core of Reacharound comes from [Quark](https://github.com/VazkiiMods/Quark) by Vazkii. The licence allows no commercial use.
- **Cloth Config** by shedaniel ([LGPL-3.0](https://github.com/shedaniel/cloth-config)), ported along with it.
- Horizon port by [ItsTheLemon](https://github.com/ItsTheLemon), written with the help of AI (Claude).

This port is released under **CC-BY-NC-SA-3.0**, the original's licence: [LICENSE](LICENSE). Bundled libraries keep their own: [LICENSE-cloth](LICENSE-cloth). The icon is cut from a screenshot of this port and isn't the original's logo.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
