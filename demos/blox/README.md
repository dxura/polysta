# Blox

A co-op building sandbox for up to four players. Fly over rolling grasslands that generate as you travel, build with seven block types, and use TNT to excavate deep craters. The world extends horizontally, with bedrock at Y −96 and a building ceiling at Y 150.

Open this folder in Polysta Studio with **File › Open folder…** and play `Scenes/Main.scene`. Use **Open another player** next to Stop to join the same world from another tab. The demo uses scripting API 18 for runtime meshes. Blox's player prefab gives each builder a blocky avatar and scripted flight that collides with terrain and walls.

| Control | Action |
|---|---|
| WASD, mouse, Space | Move, look, jump |
| 1–7 | Select a block |
| Left mouse | Break the targeted block |
| Right mouse | Place the selected block on the targeted face |
| E | Light the targeted TNT or throw a charge |
| Double-tap Space | Toggle creative flight |
| Space / Ctrl / Shift while flying | Ascend / descend / boost |
| C | Toggle first- and third-person views |

Each charge can carve a crater about 36 blocks across and 25 blocks deep. Edits survive leaving and returning to a chunk and are shared with late joiners during the current session. The scripts generate terrain and trees deterministically and mesh only exposed faces. The material packs the original 32×32 Blox tiles and the archived Blox explosive texture into a padded atlas. Distant hills use a lower-detail mesh so they stay visible in clear air.
