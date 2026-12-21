Two additions for 2D light occluders: tile maps that merge their occluders into larger outlines, and occluders made from a sprite's opaque pixels at run time.

## Merging tile map occluders

A `TileSet` occlusion layer gives each tile its own occluder polygon, and a `TileMapLayer` makes one light occluder for each of them. That costs twice:

- A wall 40 tiles long is 40 occluders, and every light with shadows draws all of the ones in its range.
- The edges between neighbouring tiles cast shadows of their own. With a cull mode on the polygons, so that the lit face of a wall is not shadowed by its own front edge, those inner edges are back faces and show up as dark wedges across the wall body (the seams of godot#111463).

`TileMapLayer.occlusion_merge` joins them:

| Property | Default | Effect |
|---|---|---|
| `occlusion_merge` | `false` | Union the closed occluder polygons of the tiles, one set of outlines per physics quadrant and occlusion layer. |
| `get_occluder_count()` | | How many occluders the layer has in the rendering server right now. |

Within a physics quadrant (`physics_quadrant_size`, 16 x 16 tiles by default), the closed polygons of one occlusion layer that share a cull mode are unioned. The edges between tiles disappear, collinear points are removed, and a ring of tiles keeps its hole as a second outline wound the other way, so culling works on the inside of the ring too. The shadow outline of the whole is the same as the tiles gave on their own.

### What to know

- Open polygons (`closed` off) are not merged.
- Each quadrant is merged on its own, so a seam remains on the border between two quadrants. Raise `physics_quadrant_size` to merge over larger areas.
- A change to one tile rebuilds the occluders of its whole quadrant. That is cheap at the default size. For a huge quadrant on a map that changes every frame it is not.
- Tiles keep the light mask and `sdf_collision` of their occlusion layer, so tiles of different layers are never merged together.
- Off by default. With it off, a layer makes exactly the occluders it always did, and the picture is byte for byte the same as before.

### Example

```gdscript
var layer := $TileMapLayer
layer.occlusion_merge = true
print(layer.get_occluder_count())  # one per merged outline, not one per tile
```

### Cost

A 160 x 160 cell cave of about 11,000 tile occluders with six shadow casting lights drops to 262 merged outlines: the frame's CPU time goes from 2.7 ms to 0.2 ms and its GPU time from 0.67 ms to 0.21 ms (a wall-heavy city map: 7,200 to 400 occluders). Building the occluders takes a little longer, and changing one tile rebuilds its quadrant (0.4 ms instead of 0.1 ms). `webgpu_tests/lighting_2d_occluders/bench.sh` reproduces it, and `webgpu_notes/TASKS.md` 4.152 has the rest.

## Occluders from a sprite's alpha

`Sprite2D.create_light_occluder_from_alpha(epsilon = 2.0, grow = 2, shrink = 0)` is the run time counterpart of the editor's **Create LightOccluder2D Sibling**, and traces exactly the same outline (the editor calls the same function). It returns one new `LightOccluder2D` for each separate opaque shape of the frame the sprite is showing:

```gdscript
for occluder in $Sprite2D.create_light_occluder_from_alpha():
    $Sprite2D.add_child(occluder)
```

The polygons are in the sprite's local space, with `offset`, `centered`, `flip_h` and `flip_v` applied, and the nodes are not in the tree yet: add them as children and they follow the sprite. `epsilon` is the simplification in pixels, `grow` and `shrink` move the traced edge by that many pixels first.

It reads the texture's image back from the GPU. On the web that read back does not arrive synchronously, so for textures loaded from the project, make the occluders in the editor and save them in the scene.

The editor's trace also had a bug for frames and regions that do not start at the texture's origin: the outline was clipped against the frame's place in the texture instead of its own size, which failed with an error and left the outline unexpanded. That is fixed in the shared function.

## Renderer support

Both work with every renderer, as they only change which occluders exist.
