# Maavi Games power for Kiro

Connects Kiro to the hosted [Maavi Games](https://maavi.nl) MCP server, so Kiro can make a
branded prize wheel, scratch card or memory game for a trade-show booth, café or shop, publish
it, add its embed code to the site you are building and read its plays and leads.

## Install

In Kiro: Powers panel → Add Custom Power → Import power from GitHub, and give

```
https://github.com/ThimoDEV/maavi-games-mcp/tree/main/kiro-power
```

Then ask, for example: "Make a prize wheel for our booth: 50 tote bags first, then 10% off."

## What's inside

- `plugin.json`: the manifest
- `mcp.json`: the remote server, `https://maavi.nl/api/mcp` (Streamable HTTP)
- `skills/make-prize-game/SKILL.md`: the steps from draft to published game
- `dev.kiro/INSTRUCTIONS.md`: the overview Kiro reads when the power activates

## API key

Making drafts needs no key. To save, publish, read results and end a game, make a key in Maavi
Games under Account → API keys and add it to the power's `maavi-games` server as a header:

```json
"headers": { "Authorization": "Bearer mg_your_key" }
```

The tools are listed in the [main README](../README.md#tools).

## Privacy and support

- Privacy policy: https://maavi.nl/legal/privacy
- Terms: https://maavi.nl/legal/terms
- Support: contact@maavi.nl

Released under the [MIT License](../LICENSE).
