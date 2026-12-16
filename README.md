# ANTIAGENCY Effects

“Turn just the jellyfish into glowing dots. Leave the water clean.”

Get a layer stack, starting values and a way to check the result at delivery size. Six recipes for moving footage, available through three skills and a public MCP server.

[Browse the looks](https://effects.antiagency.org) · [Watch the MCP walkthrough](https://effects.antiagency.org/review.mp4)

## Claude Code

```text
/plugin install antiagency-effects --marketplace antiagency-org/antiagency-effects
```

If your version uses two steps, run `/plugin marketplace add antiagency-org/antiagency-effects` and then `/plugin install antiagency-effects@antiagency`. Run `/mcp` to check the connection.

## Other MCP clients

Add `https://effects.antiagency.org/mcp` as a Streamable HTTP server with no authentication. Keep one connection active. [Setup guide](https://effects.antiagency.org/connect)

## Try a shot

| Ask for | Recipes |
|---|---|
| Ghost trails behind a dancer, present exposure sharp | [Late Checkout](https://effects.antiagency.org/late-checkout) · [Three Clocks](https://effects.antiagency.org/three-clocks) |
| Glowing dots on a jellyfish or a metal object behind a guitarist | [Cold Pins](https://effects.antiagency.org/cold-pins) · [False Dawn](https://effects.antiagency.org/false-dawn) |
| Misregistered print dots or ink hatching on concert footage | [Off Register](https://effects.antiagency.org/off-register) · [Dry Nib](https://effects.antiagency.org/dry-nib) |

The two read-only tools accept fixed values. Pass `motion`, `print`, `depth` or `all` as the family to `list_effects`. Pass a returned ID to `get_effect_recipe`. Controls use a 0–100 scale.

## Access and licence

The only service endpoint in this plugin is `https://effects.antiagency.org/mcp`. It receives protocol metadata and a family or recipe ID. No login, API key, executable hooks or file access required. The server cannot edit a timeline, take payment or access media. Keep private information out of requests.

The [MIT licence](LICENSE) covers the plugin configuration and skills. The brand, logo, hosted content and desktop editor are separate.

Maintained by ANTIAGENCY · [info@antiagency.org](mailto:info@antiagency.org) · [Support](https://effects.antiagency.org/support) · [Privacy](https://effects.antiagency.org/privacy) · [Service terms](https://effects.antiagency.org/terms)
