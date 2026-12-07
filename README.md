<p align="center">
  <a href="https://polysta.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/readme/banner-dark.png">
      <img src=".github/readme/banner-light.png" alt="Polysta" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://polysta.com"><img src=".github/readme/play.png" alt="Play" height="44"></a>
  <a href="https://polysta.com/studio"><img src=".github/readme/studio.png" alt="Open the Studio" height="44"></a>
  <a href="https://discord.gg/5EBGkPuBtW"><img src=".github/readme/discord.png" alt="Discord" height="44"></a>
  <a href="../../issues/new"><img src=".github/readme/bug.png" alt="Report a bug" height="44"></a>
</p>

Polysta makes 3D games in the browser. You build a game in the Studio and publish it, and anyone with the link plays
it. This repository has the showcases and demos, and the issues for bug reports and suggestions.

## Showcases

Each folder in [`showcases/`](showcases) is a small project about one part of the engine. Open one from
**File › New project… › Showcases** in the Studio, or from the table.

| Showcase | What it shows | |
|---|---|---|
| Interaction | Doors, buttons, gates and a lift: `IPressable`, RPCs, `[Sync]`. | [Open](https://polysta.com/studio?showcase=interaction) |
| Physics | Jump pads (with an updraft effect), trigger zones, mass on a ramp, bounciness. | [Open](https://polysta.com/studio?showcase=physics) |
| Health | A blaster that leaves sparks and holes, target dummies, spikes under a danger volume, a medkit, fall damage. | [Open](https://polysta.com/studio?showcase=health) |
| Sound | Footsteps per material, pitch, 3D sound, mixer buses. | [Open](https://polysta.com/studio?showcase=sound) |
| Animation | Clips by name, clips on one body part, scripted movement. | [Open](https://polysta.com/studio?showcase=animation) |
| HUD | Labels over things, a time trial, coins that burst into sparkles. | [Open](https://polysta.com/studio?showcase=hud) |
| Multiplayer | Connections, a shared counter, spawning, ownership. | [Open](https://polysta.com/studio?showcase=multiplayer) |
| Rendering | Particle emitters and one-shot effects, decals and paint, post-processing volumes, moving lights. | [Open](https://polysta.com/studio?showcase=rendering) |

The Studio reads the showcases from the `main` branch. A change merged here shows up without a release.

### Changing one

A showcase is a project (`polysta.json`, `assets.json`, `Scenes/`, `Scripts/`, `Prefabs/`, `Particles/`) with a `showcase.json`:

```json
{
  "title": "Health",
  "description": "Damage and healing",
  "icon": "favorite",
  "order": 3,
  "start": "Main"
}
```

| Field | What it is |
|---|---|
| `title` | Its name in the list. |
| `description` | One line under the name. |
| `icon` | A [Material Symbols](https://fonts.google.com/icons) name. |
| `order` | Its place in the list, lowest first. |
| `start` | The scene it opens on. `Main` if not given. |

Only text files are read: `.scene`, `.prefab`, `.material`, `.particle`, `.poly`, `polysta.json` and `assets.json`.
Use the built-in shapes, humanoid, sounds and textures (Splat, Scorch, Bullet Hole, Ring, Arrow), not imported
models, sounds or images.

To change one, open its folder in the Studio with **File › Open folder…**, save, and open a pull request.

## Demos

Larger games in [`demos/`](demos), published to Polysta by hand.

| Demo | What it is |
|---|---|
| [Disasters](demos/disaster) | Meteors, boulders and lightning strikes. |
| [Blox](demos/blox) | Co-op voxel building, streaming grasslands, creative flight, and TNT. |

## Feedback

Reports and suggestions sent from Polysta's feedback form are filed here as [issues](../../issues). You can also
[open one](../../issues/new) yourself, or ask on [Discord](https://discord.gg/5EBGkPuBtW).
