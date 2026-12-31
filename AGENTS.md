# Ballpoint pen: notes for AI agents

One adjustable stick pen for Blender, with its cap on, off or on the other end. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Ballpoint pen.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Ballpoint pen.blend", link=False) as (src, dst):
    dst.objects = ["Ballpoint pen"]
pen = dst.objects[0]
bpy.context.scene.collection.objects.link(pen)

modifier = pen.modifiers["Ballpoint pen"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Cap"]).value = 'Posted'
pen.update_tag()
```

## What to rely on

- **Origin:** under the middle, on the table. The point is towards -X.
- **Caps:** `On`, `Posted`, `Off`.
- **Material slots:** `Barrel`, `Colour`, `Metal`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **The barrel is solid,** so a clear one won't show ink inside.

## Change it

The script is `ballpoint-pen/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render every cap position, and the point close up, at all three detail levels.
