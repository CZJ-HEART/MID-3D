# MID-3D

[简体中文](README.md) · [All downloads](https://github.com/CZJ-HEART/MID-3D/releases/tag/v1.0.0) · [Lighthouse example](models/U74/README.en.md) · [CC BY 4.0](LICENSE)

**93 model sets from *Echoes of the Horizon · Boundless*** by **MID（CZJ-HEART）**. Explore the floating cities, fly through an arch in the ice, or take apart a working harbour. Each ZIP has an editable Blender scene, three visible levels of detail and a separate collision mesh.

**Start with one model** — [Firefly Bay Lighthouse](https://github.com/CZJ-HEART/MID-3D/releases/download/v1.0.0/U74-Firefly-Bay-Lighthouse.zip) · [Sky Ray](https://github.com/CZJ-HEART/MID-3D/releases/download/v1.0.0/U47-Sky-Ray.zip) · [Cloudship](https://github.com/CZJ-HEART/MID-3D/releases/download/v1.0.0/U41-Cloudship.zip)

## Browse the collection

Choose a category to see every model from three angles and download individual ZIP files.

| [![Orbital stations](previews/U06/U06-1.jpg)](catalog/orbital.md) | [![Cloud cities and craft](previews/U41/U41-1.jpg)](catalog/clouds.md) | [![Creatures and fossils](previews/U47/U47-2.jpg)](catalog/life.md) |
|:---:|:---:|:---:|
| **[Orbital stations](catalog/orbital.md)** · 9 | **[Cloud cities and craft](catalog/clouds.md)** · 8 | **[Creatures and fossils](catalog/life.md)** · 7 |

| [![Telescopes and ice harvesting](previews/U51/U51-2.jpg)](catalog/instruments.md) | [![Ice fields and polar research](previews/U04/U04-1.jpg)](catalog/ice.md) | [![Moons and comets](previews/U34/U34-1.jpg)](catalog/rings.md) |
|:---:|:---:|:---:|
| **[Telescopes and ice harvesting](catalog/instruments.md)** · 6 | **[Ice fields and polar research](catalog/ice.md)** · 11 | **[Moons and comets](catalog/rings.md)** · 7 |

| [![Coasts and caves](previews/U67/U67-1.jpg)](catalog/coast.md) | [![Forests and reefs](previews/U72/U72-1.jpg)](catalog/flora.md) | [![Harbours and boats](previews/U74/U74-1.jpg)](catalog/port.md) |
|:---:|:---:|:---:|
| **[Coasts and caves](catalog/coast.md)** · 9 | **[Forests and reefs](catalog/flora.md)** · 7 | **[Harbours and boats](catalog/port.md)** · 3 |

| [![Volcanoes and geothermal systems](previews/U62/U62-1.jpg)](catalog/lava.md) | [![Rock and crystal formations](previews/U93/U93-1.jpg)](catalog/salt.md) | [![Saltworks and aqueducts](previews/U90/U90-2.jpg)](catalog/canal.md) |
|:---:|:---:|:---:|
| **[Volcanoes and geothermal systems](catalog/lava.md)** · 12 | **[Rock and crystal formations](catalog/salt.md)** · 10 | **[Saltworks and aqueducts](catalog/canal.md)** · 4 |

## Using the files

1. **Download** the ZIP for a model in the catalogue or in Releases. GitHub’s green **Code → Download ZIP** includes the catalogues, previews and U74 sample only.
2. **Edit** the `.blend` in Blender. All 93 files were tested in Blender 5.2.6 LTS. Select a mesh and press Numpad Period to frame it. Several sets contain scattered parts or specimens. The bounds centre in `model.json` helps locate them.
3. **Import** one of `near`, `mid` or `far` for display. Use `hull` only for collision. Visible GLBs use vertex colours (`COLOR_0`). The files retain their original scale in metres. Blender is Z-up and glTF is Y-up. Move all levels and markers together when recentering.
4. **Recreate motion and lighting** in your engine. The downloads contain static assets. In-game shaders, water, weather and simulation are separate. For large terrain, preview the far mesh first.

The [lighthouse guide](models/U74/README.en.md) shows the model in Blender and in the game.

<details>
<summary>Download all 93 ZIPs with GitHub CLI (4.56 GB)</summary>

Run this in an empty directory with [GitHub CLI](https://cli.github.com/) installed and signed in. The command also downloads the checksum list.

```sh
gh release download v1.0.0 --repo CZJ-HEART/MID-3D --pattern "U*.zip" --pattern "SHA256SUMS.txt"
```

</details>

## Licence and credit

**MID（CZJ-HEART）** licenses the models under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You can modify, redistribute and use them commercially. Keep the creator, source and licence links in your credits and indicate any changes. The licence covers the published models. Game code, music and other scenery shown in the game screenshot are excluded.

> MID-3D · MID（CZJ-HEART） · https://github.com/CZJ-HEART/MID-3D · CC BY 4.0 https://creativecommons.org/licenses/by/4.0/

[Licence text](LICENSE) · [Release checksums](https://github.com/CZJ-HEART/MID-3D/releases/download/v1.0.0/SHA256SUMS.txt) · [Machine-readable catalogue](catalog.json)
