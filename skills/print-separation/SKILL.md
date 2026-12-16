---
name: print-separation
description: Plan print effects on moving footage. Use for CMY halftone dots, off-register colour plates or moving pen hatching.
---

# Moving print

Choose Off Register for separate colour plates or Dry Nib for a pen texture. Explain how highlights behave. Size the grid at delivery resolution and pick a frame with fine detail to inspect for shimmer.

Use the starting points below when working locally. If the ANTIAGENCY Effects MCP tools are connected, look up the chosen ID with `get_effect_recipe` for current values. To compare options, call `list_effects` with family `print`. Pass only the ID or family. Keep footage, paths and shot descriptions local.

Give the user a proposed edit, one set of starting values on the 0–100 control scale and a visual check. If lookup fails, identify the values as bundled defaults. The recipe tools only read settings. Never claim an edit was applied based on a lookup alone.

## [Off Register](https://effects.antiagency.org/off-register) (`off-register`)

Convert small image cells to separate cyan, magenta and yellow dots. Print onto warm paper with multiply. Shift the outer plates horizontally and keep the centre plate fixed.

Start with pitch 11, slip 76, mix 86. Reduce slip before shrinking dots if eyes lose definition. Test at delivery resolution.

## [Dry Nib](https://effects.antiagency.org/dry-nib) (`dry-nib`)

Sample light per cell. Rotate a dark line over paper. Make each line thicker in shadow, reduce in highlights and keep a small amount of the original exposure.

Start with pitch 15, angle 61, mix 92. Keep cell spacing consistent when resizing. Inspect the thinnest strings for flicker.
