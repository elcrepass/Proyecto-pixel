# External repositories

Repositories this project uses or looks at, and how each one is brought in.

| Repo | How | Where | Why |
|---|---|---|---|
| [mankidev/codixel](https://github.com/mankidev/codixel) | Vendored (MIT) | `.claude/skills/codixel/` | Claude Code skill: pixel art from reference images, rigging, animation, effects |
| [YonnyAg/pixelart-studio](https://github.com/YonnyAg/pixelart-studio) | Vendored (MIT) | `tools/pixelart-studio/` | Desktop app that converts images to pixel art for sprite prep |
| [mrdoob/three.js](https://github.com/mrdoob/three.js) | Reference only, not copied | — | Ideas and examples only (see below) |

## three.js

three.js is a JavaScript 3D library for the browser. This project runs on
Godot 4.8 with C# (`project.yaml`), which cannot load it, so no code from it is
in this repo. Keep it as a reference for techniques worth porting by hand to
Godot shaders or C#:

- Examples gallery: https://threejs.org/examples/
- Post-processing passes (pixelation, dithering, outlines):
  https://github.com/mrdoob/three.js/tree/dev/examples/jsm/postprocessing
- Its `RenderPixelatedPass` example: https://threejs.org/examples/#webgl_postprocessing_pixel

three.js is MIT-licensed. If code is ever ported closely, keep its copyright
notice with the ported file.
