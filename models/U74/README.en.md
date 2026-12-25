[← Back to catalogue](../../README.en.md)

# MID-3D · Firefly Bay Lighthouse

[简体中文](README.md) · [Download lighthouse ZIP](https://github.com/CZJ-HEART/MID-3D/releases/download/v1.0.0/U74-Firefly-Bay-Lighthouse.zip) · [CC BY 4.0](../../LICENSE)

**U74** is a lighthouse you can fly through in *Echoes of the Horizon · Boundless*. A pair of curved supports holds the lantern above the harbour. A maintenance pod rides the outer rail. From sea level, the open centre frames the night sky.

![A fighter approaching the lighthouse and bridge over Firefly Bay](../../previews/harbour.jpg)

*In-game view. The download contains the lighthouse. The ship, water, harbour, sky and moving light beams belong to the game scene.*

## Model previews

| Tower and foundation | Lantern and lens | Service pod and rail |
|:---:|:---:|:---:|
| ![Full tower](../../previews/tower.jpg) | ![Lantern detail](../../previews/lens.jpg) | ![Service pod detail](../../previews/arch.jpg) |

These three views were rendered from the included Blender file. Select an image for the full resolution.

## Choose a file

Open [U74.blend](U74.blend) to edit the lighthouse. It contains 71 mesh objects, lights, a camera and reference markers. Tested in Blender 5.2.6 LTS with no external textures required.

For a game engine, start with one visible level of detail. Add the collision mesh separately if needed.

| File | Use | Triangles |
|---|---|---:|
| [U74-near.glb](U74-near.glb) | Fly-throughs and close-ups | 118,680 |
| [U74-mid.glb](U74-mid.glb) | Mid-range flight | 59,132 |
| [U74-far.glb](U74-far.glb) | Distant views | 25,286 |
| [U74-hull.glb](U74-hull.glb) | Collision only, no materials. Hide this mesh. | 25,286 |

## Import tips

- **Finding the tower** — The files retain the harbour's world coordinates. Select a mesh in Blender and press Numpad Period to frame it. The base reference point is `(1256, 2788, 0)` metres in Blender and `(1256, 0, -2788)` in glTF. Move the meshes and markers together when recentering.
- **Colour** — The visible meshes use vertex colours. Use Material Preview in Blender or a shader that reads `COLOR_0` in your engine.
- **Scale and axes** — Units are metres. Blender uses Z up and glTF uses Y up.

## Licence and credit

[**MID（CZJ-HEART）**](https://github.com/CZJ-HEART) licenses the lighthouse models under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may use, adapt and redistribute them commercially. Credit the creator, link to the source and licence, and indicate changes. The model licence excludes other game content shown in the previews.

Suggested credit

> Firefly Bay Lighthouse U74 · MID（CZJ-HEART） · https://github.com/CZJ-HEART/MID-3D · CC BY 4.0 https://creativecommons.org/licenses/by/4.0/

[Full licence text](../../LICENSE)
