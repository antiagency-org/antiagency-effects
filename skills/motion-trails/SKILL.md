---
name: motion-trails
description: Plan ghost trails, repeated poses or RGB time delays for moving footage. Use when a dancer needs echoes or colour channels should follow motion at different times.
---

# Motion trails

Choose Late Checkout for distinct poses or Three Clocks for colour separation. Give one first adjustment. Convert offsets from 24 fps by multiplying by the shot frame rate divided by 24 and rounding to whole frames. Keep the current exposure sharp and stop history at each cut.

Use the starting points below when working locally. If the ANTIAGENCY Effects MCP tools are connected, look up the chosen ID with `get_effect_recipe` for current values. To compare options, call `list_effects` with family `motion`. Pass only the ID or family. Keep footage, paths and shot descriptions local.

Give the user a proposed edit, one set of starting values on the 0–100 control scale and a visual check. If lookup fails, identify the values as bundled defaults. The recipe tools only read settings. Never claim an edit was applied based on a lookup alone.

## [Late Checkout](https://effects.antiagency.org/late-checkout) (`late-checkout`)

Keep the current take sharp. Screen five earlier exposures in declining opacity. Move each echo sideways and clamp history to the start of the take.

Start with delay 85, drift 58, mix 98. Shorten delay before reducing mix if the face doubles. Feather any exposed border.

## [Three Clocks](https://effects.antiagency.org/three-clocks) (`three-clocks`)

Keep red on the current frame. Read green and blue from separate earlier frames. At 24 fps start around six and fifteen frames back. Clamp at cuts.

Start with greenLag 80, blueLag 95, mix 100. Protect skin with a local matte if channel separation removes the eyes.
