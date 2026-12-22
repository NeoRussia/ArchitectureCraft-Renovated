# ArchitectureCraft: Renovated

A 1.12.2 continuation of [TridentMC/ArchitectureCraft](https://github.com/TridentMC/ArchitectureCraft).
More features will follow.

Based on TridentMC branch `1.12` at `8f85b04` (release `1.12-3.108`).
This is not an official TridentMC release.

*Distinguished architectural features for your Minecraft buildings, restyled for Kyn's sensibilities.*

![ArchitectureCraft: Renovated](docs/images/renovated.png)

## Current additions

The shape IDs `94-116` are the same as GTNH's fork, so existing IDs `0-93` are
untouched. Every ID from `117` up is this fork's own:

| IDs | Shapes |
|---|---|
| 94-102 | Slope A start/end, Slope B start/middle/end, Slope C 1-4 |
| 103-111 | The same nine slopes, self-emissive |
| 112 | Roof Tile, self-emissive |
| 113 | Square, self-emissive |
| 114 | Slab, self-emissive |
| 115 | Angled Roof Ridge |
| 116 | Double Roof Tile |
| 117 | Wall |
| 118 | Fence |
| 119-128 | Siding versions of Roof Tile and the nine slopes |
| 129 | Paneling |
| 130 | Double Siding |
| 131 | GregTech |
| 132-149 | Corner wedges: A/B/C families in 2, 3 and 4 bands, plus glow duplicates |
| 150 | Corner Pillar |
| 151 | Round Inner Corner Ramp |
| 152 | Glow Paneling |
| 153 | Walrus |
| 154 | Cladding Corner Pillar |

The shapes use the existing `architecturecraft:shape` block and `TileShape`.
They add no new block, tile entity or per-shape blockstate. The glow
shapes use the existing `LIGHT` blockstate at level 15; GTNH's separate
`shapeSE` block is not used.

The sawbench has eleven pages: Roofing, Slopes, Rounded, Classical, Window,
Arches, Railings, Glow, Glow 2, Siding and Other. **Slopes** holds the nine
slopes and the nine corner wedges; **Glow 2** holds the glowing wedges.
**Other** holds Cladding Sheet, Slab, the three stairs, Angled Roof Ridge,
Double Roof Tile, Wall, Fence, Corner Pillar, Cladding Corner Pillar, the
GregTech plaque and the Walrus. The icon atlas is split at ID 110, following
GTNH: IDs 0-109 use `shapemenu_items.png`, IDs 110+ use
`shapemenu_items_1.png`.

### Wall

The wall is one shape that derives its arms from the world: it connects to
another wall shape and to any full cube, and re-renders when a neighbour
appears or disappears. A straight north-south or east-west run uses a slim
core; isolated walls, corners, T junctions and crossings use the full post.
The 16 horizontal connection masks therefore need no separate shape IDs, and
the `disabledConnections` bits of `TileShape` still apply for chisel control.
Three material blocks make four walls. The wall has no rotation (hammer use does
nothing) and does not accept cladding.

### Fence

The fence follows vanilla behaviour: a 4×16×4 post with two thin rails
towards every side that connects to another fence or to a full cube. It uses
the same connection rules as the wall (including `disabledConnections`), has
no rotation and no cladding. Collision is 1.5 blocks high, as in vanilla, so
the fence cannot be jumped over from flat ground; the selection box stays one
block tall. Three material blocks make four fences.

### Corner Pillar

A quarter column: half a block by half a block wide and a block long. Its long
axis follows the face it is placed against, so it stands upright on a floor or a
ceiling and runs along the wall's normal, sticking out of a wall, with the corner
taken from the aim. With shift it lies on the face that was picked, the long axis
running along the edge clockwise from the corner you aim at, so the four corners
of a face give its four edges. One material block makes four, and a piece placed
beside another takes its direction and its paintbrush turn, so a run stays
straight and stays decorated. It does not accept cladding.

### Siding

The Siding page holds upright versions of Roof Tile and the nine slopes.
They use the same geometry, profiles and connections as the roofing shapes but
always place on their side: on a wall the visible face points out of the wall,
on the floor or ceiling the piece stands upright facing the player. The sloped
face uses the model's own UVs with the grain turned, so a wall piece does not
show its material sideways. Each entry has its own shape ID, so the roofing
shapes are unchanged.

Paneling is a 3 px vertical panel, flush with the block boundary, that mounts
on the face you click. Cladding can be applied to its room-facing side. One
material block makes four panels.

Double Siding is a full block split vertically down the middle: one half is
the base material, the other takes the cladding material. Without cladding the
whole block reads as the base material.

### Paintbrush

The Architect's Paintbrush turns a shape's texture a quarter turn on right
click, and mirrors it on shift-right click. It changes only the texture: the
hammer turns the shape itself, and the chisel toggles connections or strips
cladding. The orientation is stored per block, saved with the tile and sent to
clients; a piece placed against one it joins inherits it, so a run keeps its
grain. It is crafted from white wool, string, two orange dye and two sticks.

## Compatibility

- Minecraft 1.12.2, Forge 14.23.4.2747 (the build target; the 14.23.5 line
  works too), Java 8, Cleanroom 0.7.x.
- No required dependencies: drop the jar into `mods/`. Pulsar, Demonica, The One
  Probe and shader packs are optional.
- Existing shape IDs `0-93` and existing worlds/structures are unchanged.
- A shape made with the new IDs in a world loaded by an older build will fall
  back to `ROOF_TILE` (the mod's unknown-ID fallback), not crash.
- The sawbench stores its selected page and slot by index, and the page list has
  grown; a save made with more pages than the build reading it has may name a
  page that build does not know.

## Rendering and behaviour

- A shape needs the tool its material needs, and a material with a second,
  emissive layer draws it over the base. The switch is `Overlay layer` in
  `config/architecturecraft.cfg`.
- The One Probe is supported when installed: a shape shows its name and
  material, the cladding, the light it emits, the connections of a wall or
  fence, and, while sneaking, the paintbrush turn.
- A shader pack can see what a shape is made of when Demonica is installed: the
  material's block id, and the glazing's own id on window shapes, so the pack's
  light, glass and material rules apply to shape faces. The `Shader material
  ids` switch turns it off; details in [docs/shaders.md](docs/shaders.md).
- [Pulsar](https://github.com/Sumire-Labs/Pulsar) RGB light: shape faces take its
  per-position light like the blocks around them, a shape emits its material's
  colour at its own light level, stained-glass shapes filter light like the
  glass, and a held or dropped shape lights at its level. Optional and
  dependency-free; described in [docs/pulsar.md](docs/pulsar.md).
- Slab and panelling faces take their light from the block in front of the
  face, as vanilla slabs do; a layer of them no longer darkens toward the
  middle. Slopes and curved shapes keep the general shape light sampling, and
  partial shapes keep their existing light opacity.
- Picking follows sliced shapes: straight slopes and upright sidings use
  stepped slices, as do wedges and sliced models such as the round inner
  corner, the ramp and panelling. Corners, ridges, valleys and unsliced models
  use their bounding box.

## Known limitations

- The selection outline is still a single bounding box. Clicks on slopes and
  sliced models follow the finer pick boxes, but the wireframe keeps the union
  box.
- Tools that copy a block state instead of the tile entity -- the released 1.12
  Better Builder's Wands and Building Gadgets -- put down a default Roof Tile
  of oak planks, whatever was copied. The shape, both materials and the
  orientation live in `TileShape`, so they cannot be reproduced from the state
  alone. WorldEdit copies tile entities and duplicates shapes correctly.
- Distant Horizons renders distant shapes as solid stone: it bakes one sprite
  per block state, and the material is tile-entity data.

See [CHANGELOG.md](CHANGELOG.md) for what changed in each release.

## Build

The 1.12 branch uses Gradle 4.1, ForgeGradle 2.3 and a Java 8 JDK. The included
wrapper downloads Gradle 4.1.

```powershell
$env:JAVA_HOME = "<path-to-a-JDK-8>"
# Optional: keep the Gradle cache inside the checkout.
$env:GRADLE_USER_HOME = "$PWD\.gradle-home"
.\gradlew.bat build --console=plain
```

## Credits and licence

See [CREDITS.md](CREDITS.md) for the per-contributor asset and code credits.

- Original ArchitectureCraft: Greg Ewing (gcewing), MIT.
- 1.12 port: TridentMC / darkevilmac / unascribed contributors, MIT.
- Renovated fork: Neeyo (maintainer), MIT.
- GTNH shape additions: Sampsa (slopes), Superfrogman98 (angled ridge, double
  roof tile, glow icons), Imgood (glow category), MIT.
- Double Roof Tile geometry uses the GTNH model; its front/back faces are a
  diagonal base/cladding split, not duplicate quads.

The project is MIT. See [LICENSE](LICENSE) and [NOTICE](NOTICE) for the
upstream and GTNH notices.
