---
name: subject-composite
description: Plan selective video effects with a subject matte. Use for glowing point clouds on one subject, clean backgrounds or 3D objects behind a moving silhouette.
---

# Subject compositing

Give the layer order from bottom to top. Name the layer that gets the effect and the layer that stays clean. A colour key can work for an even background. Switch to a tracked matte if the background and foreground share colours.

Use the starting points below when working locally. If the ANTIAGENCY Effects MCP tools are connected, look up the chosen ID with `get_effect_recipe` for current values. To compare options, call `list_effects` with family `depth`. Pass only the ID or family. Keep footage, paths and shot descriptions local.

Give the user a proposed edit, one set of starting values on the 0–100 control scale and a visual check. If lookup fails, identify the values as bundled defaults. The recipe tools only read settings. Never claim an edit was applied based on a lookup alone.

## [Cold Pins](https://effects.antiagency.org/cold-pins) (`cold-pins`)

Stack an untouched water plate, the subject with a soft matte and a point pass restricted to that alpha. Estimate ambient colour per row. Reject the blue spill before sampling dots. Displace by local brightness.

Start with spacing 37, glow 68, relief 54. Check the first, middle and last frame for a rectangular grid. A bright reflection creates false depth.

## [False Dawn](https://effects.antiagency.org/false-dawn) (`false-dawn`)

Separate the red background, put a rendered metal object on a middle track and restore a clean foreground copy with a feathered red-channel holdout. Apply the colour fold only to the lower layer.

Start with scale 84, spin 51, redThreshold 41, feather 20. Check gaps between fingers and strings. Red clothing needs a tracked foreground matte.
