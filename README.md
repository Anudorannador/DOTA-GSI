# DOTA GSI

## Screenshot

![png](./assets/clipboard_2026-01-09_22-42.png)

## Monorepo containing two projects:

- `dota-gsi-server/`: Rust server that receives Dota 2 Game State Integration (GSI) payloads
- `dota-gsi-web/`: Web UI (Vite + React)

## Dota 2 GSI Config (Linux)

1. Enable GSI: Steam → Library → Dota 2 → Properties → Launch Options, add
   `-gamestateintegration` (Dota only loads GSI configs when launched with it).

2. Put `gamestate_integration_sidecar.cfg` into the `gamestate_integration`
   folder inside your Dota install. Its location depends on how Steam is
   installed:

   - Native Steam:   `~/.steam/steam/steamapps/common/dota 2 beta/game/dota/cfg/gamestate_integration/`
   - Newer/alt path: `~/.local/share/Steam/steamapps/common/dota 2 beta/game/dota/cfg/gamestate_integration/`
   - Flatpak Steam:  `~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/common/dota 2 beta/game/dota/cfg/gamestate_integration/`

   Not sure which one? Find it with:

   ```bash
   find ~ -type d -path '*dota 2 beta/game/dota/cfg' 2>/dev/null
   ```

   Create the `gamestate_integration` subfolder if it is missing. The file name
   must start with `gamestate_integration_`, then restart Dota 2.

Important:

- The `auth.token` in this file must match `GSI_AUTH_TOKEN` used by the server.
  Replace `YOUR_PRIVATE_TOKEN`. The server refuses that placeholder.
- `uri` must point to where this server is reachable. When the game and this
  server run on the same Linux machine, `http://127.0.0.1:3005/` is correct.
  For a separate LAN host, use its IP (e.g. `http://192.168.x.x:3005/`) and
  allow that port through the firewall.

```cfg
"dota2-gsi Configuration"
{
    "uri" "http://127.0.0.1:3005/"
    "timeout" "5.0"
    "buffer" "0.1"
    "throttle" "0.1"
    "heartbeat" "30.0"
    "data"
    {
        "auth"            "1"
        "provider"        "1"
        "map"             "1"
        "player"          "1"
        "hero"            "1"
        "abilities"       "1"
        "items"           "1"
        "events"          "1"
        "buildings"       "1"
        "league"          "1"
        "draft"           "1"
        "wearables"       "1"
        "minimap"         "1"
        "roshan"          "1"
        "couriers"        "1"
        "neutralitems"    "1"
    }
    "auth"
    {
        "token" "YOUR_PRIVATE_TOKEN"
    }
}
```

## Patch compatibility (Dota 2 7.42)

- **Facets were removed from the game in 7.41** and did not return in 7.42.
  The dashboard never rendered them; the vestigial `hero.facet` field is ignored.
- **Neutral items now have four tiers** (0:00, 15:00, 30:00, 50:00) instead of
  five. Each tier is split into four artifact pools of three; the four artifact
  choices are fixed at match start, and the current artifact can be kept when
  crafting the next tier. Enchantments still depend on the hero's primary
  attribute, and the old Tier 5 enchantments moved to Tier 4. Reforging a Tier 4
  item is unlimited from 65:00, at +6 Madstone per reforge.
- The dashboard reads the crafted Artifact + Enchantment from the `neutralitems`
  block (keep `"neutralitems" "1"` in the config above). The selection logic
  scans `tierN` keys instead of assuming a tier count, so the 5-to-4 change
  needs no code change.
- **New items** resolve icons by internal name; if the CDN has no icon yet, the
  slot shows a text label. Removed items simply stop appearing.
- Not rendered, so unaffected: glyph charges, Roshan, Tormentor, Twin Gates,
  creep timings, couriers, Item Potency, and the HP/Strength/Intelligence
  rebalance (all values arrive pre-computed in the payload).

## License

MIT. See `LICENSE`.
