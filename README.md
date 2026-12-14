<img src="icon.svg" width="64" height="64" alt="Omarchon icon">

# Omarchon — Beneath the Mountain

Dig through ten lost mines, freeze wisps and recover the lost crown. A Boulder Dash–inspired subterranean puzzle-arcade game built for [Omarchy](https://omarchy.org) **Game Vibes**.

![Omarchon title screen](preview/title.png)

## Install on Omarchy

### From the Omarchy Menu

Press **Super + Space**, open **Install → Gaming → Game Vibes**, and paste:

```text
https://github.com/thepixelgardener-create/omarchy-omarchon-game
```

### From the Terminal

```sh
omarchy games vibes install https://github.com/thepixelgardener-create/omarchy-omarchon-game
```

Omarchy clones the game into `~/Games/vibes/omarchon` and opens it in **Game Vibes** in your active desktop theme. Update installed Game Vibes games anytime with:

```sh
omarchy games vibes update
```

## Highlights

- **Ten Handcrafted Chambers**: Descend from *The Overgrowth* through terraced quarries, sunken aqueducts, volcanic shafts, concentric crystal labyrinths, and iron vaults to claim the Holy Omarchon crown.
- **Tactile Cave Mechanics**: Push resting boulders sideways, Shift-reach to dig or collect without stepping, drop boulders onto patrolling wisps to shatter them into 3×3 crystal clusters, and chain pickups within 3 seconds for up to **4×** combo points.
- **Lantern Pulse**: Freeze falling boulders and roaming wisps in ice for 4 seconds — touch frozen wisps to collect them, and gather four crystals to recharge your lantern.
- **Pixel-Raycast Headlamp & Live Theme Adaptation**: Dynamic pixel-accurate headlamp lighting, faceted rolling boulders, layered geological strata, 3D rotating crystals, and synthesized cave acoustics + score — all derived live from whichever dark or light Omarchy theme you are running.
- **Single-File Offline Build**: Runs directly from `index.html` using Game Vibes' local Three.js runtime (`../three.min.js`) with automatic run checkpoints and best-score persistence.

## Screenshots

| Copper Hollow | Obsidian Vault (Lantern Pulse) |
| --- | --- |
| ![Copper Hollow](preview/copper-hollow.png) | ![Obsidian Vault frozen pulse](preview/obsidian-pulse.png) |

| Crystal Labyrinth | Sanctum of Omarchon |
| --- | --- |
| ![Crystal Labyrinth](preview/crystal-labyrinth.png) | ![Sanctum of Omarchon](preview/sanctum.png) |

### Light Theme Adaptation

![The Quarry in Catppuccin Latte](preview/light-theme.png)

## Chambers

| # | Chamber | Quota | Time | Focus |
| --- | --- | ---: | ---: | --- |
| 01 | **The Overgrowth** | 8 | 02:40 | Digging through earth, dodging falling boulders, reaching the gate |
| 02 | **Copper Hollow** | 10 | 02:50 | Boulder pyramids, sideways pushes, Shift-reaching in place |
| 03 | **The Faultline** | 12 | 03:00 | Vertical crystal chutes, catching falling gems, freezing rockslides |
| 04 | **Obsidian Vault** | 14 | 03:10 | Wall-following wisp patrols and freeze-to-collect routes |
| 05 | **The Quarry** | 16 | 03:15 | Terraced mining benches and boulder-on-wisp crystal bursts |
| 06 | **Sunken Cistern** | 16 | 03:20 | Flooded aqueduct galleries and boulder-plugged vaults |
| 07 | **Ember Shafts** | 18 | 03:25 | Deep vertical drop shafts and timed pulse-freeze cascades |
| 08 | **Crystal Labyrinth** | 18 | 03:30 | Concentric wisp-patrolled ruin rings and carved shortcuts |
| 09 | **The Iron Depths** | 20 | 03:40 | Multi-vault gauntlet combining pushes, crushes, and pulse dashes |
| 10 | **Sanctum of Omarchon** | 16 | 03:30 | Break the final seal and claim the Holy Omarchon crown |

## Controls

| Key | Action |
| --- | --- |
| `WASD` / `Arrow keys` | Move, dig soil, and push resting boulders sideways |
| `Shift` + direction | Dig or collect an adjacent tile without stepping into it |
| `Space` / `Enter` | Start, continue, or fire Lantern Pulse (4s freeze) |
| Hold `R` | Retry the current chamber (costs one life) |
| `[` / `]` | Jump to the previous or next chamber (or `◀` / `▶` on the title screen) |
| `Esc` / `P` | Pause or resume (`Q` returns to Game Vibes while paused) |
| `H` / `/` / `F1` | Open or close the Field Guide |
| `M` | Toggle sound |

## License

[MIT](LICENSE)
