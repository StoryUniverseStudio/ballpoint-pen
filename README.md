# Ballpoint pen

One adjustable stick pen for Blender, with its cap on, off or on the other end.

![Blue, red and black ballpoint pens](images/preview.jpg)

- **Cap where you like:** on, posted or missing
- **Any barrel:** six sides, round, or anything between
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Ballpoint pen.blend`, or append the **Ballpoint pen** object to your scene. Select it and change the settings in its **Ballpoint pen** modifier.
2. **For a ready-made one,** append it from the Hero, Standard or Background file.
3. Replace the placeholder materials: **Barrel** and **Colour** go with [Plastic](https://github.com/StoryUniverseStudio/plastic), and **Metal** with [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel).

It lies along X. The origin is under its middle. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Cap | Over the point, pushed on the other end, or missing |
| Length | The length |
| Width | Side to side |
| Sides | Of the barrel. Use 48 for a round one |
| Seed | Slightly different for each number |
| Edge wear | Marks rubbed edges, for materials that show wear |
| Barrel, Colour, Metal | The materials |
| Detail | Hero, Standard or Background |

## Ready-made

| Object | Size | What it is |
|---|---|---|
| Pen | 159 mm × 13 mm × 11 mm | With its cap on |
| Pen open | 158 mm × 13 mm × 11 mm | With its cap on the other end |
| Pen without cap | 151 mm × 7 mm × 8 mm | No cap |

Sizes are X × Y × Z.

Names, sizes and origins match in every file, so you can swap one level for another.

## Where the design comes from

It's a common kind of cheap pen. The sizes are estimates, and it isn't a copy of any maker's. It's made to go with [Dorm room](https://github.com/StoryUniverseStudio/dorm-room).

## Rebuilding it

From this folder, run:

```
blender -b --factory-startup --python-exit-code 1 -P source/build.py
```

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Plastic](https://github.com/StoryUniverseStudio/plastic) and [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.0:** first version
