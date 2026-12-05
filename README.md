# Polysta

Polysta is a browser game engine and studio at [polysta.com](https://polysta.com). This repository holds the
projects we publish alongside it, and it's where bug reports and suggestions go.

## Showcases

`showcases/` holds small working projects, each covering one part of the engine: interaction, physics, health, sound,
animation, HUD and multiplayer. Open one in the studio from **File › New project… › Showcases**, or link straight to
one with `https://polysta.com/studio?showcase=<folder>`.

The studio reads them from this repository's `main` branch, so a change merged here shows up there without a release.
Each folder is a normal Polysta project (`polysta.json`, `assets.json`, `Scenes/`, `Scripts/`, `Prefabs/`) plus a
`showcase.json`:

```json
{
  "title": "Health",
  "description": "Damage and healing",
  "icon": "favorite",
  "order": 3,
  "start": "Main"
}
```

- `icon` is a [Material Symbols](https://fonts.google.com/icons) name.
- `order` sets its place in the list, lowest first.
- `start` is the scene it opens on (defaults to `Main`).

Only text files are loaded (`.scene`, `.prefab`, `.material`, `.poly`, `polysta.json`, `assets.json`), so build them
from the built-in shapes, the built-in humanoid and the built-in sounds. To change one, open its folder in the studio
(**File › Open folder…**), edit it, save, and open a pull request.

## Demos

`demos/` holds bigger example games, published to Polysta by hand:

- **disaster**: meteors, boulders and lightning strikes, run by a disaster manager.

## Feedback

Bug reports and suggestions sent from Polysta's feedback form (in the help panel and the menu) are filed here as
issues. You can also [open one](../../issues/new) directly, or talk to us on
[Discord](https://discord.gg/5EBGkPuBtW).
