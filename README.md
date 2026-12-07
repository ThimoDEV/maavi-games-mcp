# Maavi Games MCP server

<img src="logo-512.png" alt="Maavi Games" width="96" />

A remote [Model Context Protocol](https://modelcontextprotocol.io) server for
[Maavi Games](https://maavi.nl). It lets an assistant make a branded prize wheel, scratch card
or memory game for a trade-show booth, café or shop, hand the owner a link to check it, and,
with the owner's API key, publish it and read the plays and leads.

```
https://maavi.nl/api/mcp
```

- **Transport:** Streamable HTTP (POST only). Nothing to install or run.
- **Auth:** none for drafts. The owner's tools take `Authorization: Bearer mg_…`.
- **Registry name:** `nl.maavi/games` ([server.json](server.json))
- **Server card:** https://maavi.nl/.well-known/mcp.json
- **Docs:** https://maavi.nl/developers and https://maavi.nl/llms-full.txt

This repository holds only what you need to connect: this README, the `server.json` for the
MCP Registry and a [Kiro Power](kiro-power/). The server itself is hosted by Maavi; its code is
not in this repository.

## What a game is

Players open a link or scan a QR code, play on their phone or a tablet at the booth, and leave
their email to claim a reward. Every play gets a reward, and nothing is random: the owner lists
the rewards in order with how many there are of each, and each player gets the first one still
in stock. So list a limited top reward first and end with one without a limit, such as a
discount. Games are always free to enter.

## Example

Without any key, ask your assistant:

> Make a prize wheel for Bakkerij Jansen for our stand at the food fair. The first 50 players
> get a free croissant, everyone after that gets 10% off. Use the colours from
> bakkerijjansen.nl.

The assistant calls `create_game_draft` and answers with an `editUrl` such as
`https://maavi.nl/create?draft=…`. Open it to play the game, change anything and publish it
with your email. Nothing is public until you do. A draft is kept for 30 days.

With an API key you can go on:

> Save that to my account and publish it. Tomorrow, tell me how many plays and leads it got.

The assistant asks you to confirm before it publishes or ends a game.

## Tools

No key needed:

| Tool | What it does |
| --- | --- |
| `list_templates` | The three kinds of game (prize wheel, scratch card, memory game) and what each is good for. |
| `get_plans` | The plans and prices: Free, Event pass ($29 once, 7 days) and Pro ($19/month). |
| `brand_from_website` | Reads a business's name, colours and logo from its website. |
| `create_game_draft` | Makes a draft from a short description: template, organiser, texts, colours, rewards in order with stock and optional discount codes, when to ask for an email, how often one person may play. Answers with an `editUrl` for the owner. |
| `update_game_draft` | Changes a draft. Fields you give replace the draft's; the `editUrl` stays the same. |
| `get_game_draft` | A draft as it is now. |

With the owner's API key:

| Tool | What it does |
| --- | --- |
| `list_my_games` | The owner's games with their plays and leads. |
| `save_draft_to_account` | Saves a draft to the owner's account. It is not live yet. |
| `publish_game` | Makes a saved game live and answers with its link, QR code and embed code. Needs `confirm: true`, after the owner says yes. |
| `get_game_results` | Plays, wins and leads of a game per day and per source (link, QR, embed, kiosk). Counts only. |
| `end_game` | Ends a live game for good. Leads stay. Needs `confirm: true`, after the owner says yes. |

Players' email addresses never go through the MCP server. The owner exports them in the
dashboard or reads them with the REST API.

## Connect

Leave the `Authorization` header out if you only want to make drafts.

### Claude

Settings → Connectors → Add custom connector, and paste `https://maavi.nl/api/mcp`.

Claude Code:

```sh
claude mcp add --transport http maavi-games https://maavi.nl/api/mcp --header "Authorization: Bearer mg_your_key"
```

### ChatGPT

Settings → Apps & Connectors → Create (developer mode), and paste `https://maavi.nl/api/mcp`.

### Cursor

In `~/.cursor/mcp.json`, or `.cursor/mcp.json` in a project:

```json
{
  "mcpServers": {
    "maavi-games": {
      "url": "https://maavi.nl/api/mcp",
      "headers": {
        "Authorization": "Bearer mg_your_key"
      }
    }
  }
}
```

### VS Code

In `.vscode/mcp.json`. VS Code asks for the key once and stores it:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "maavi-key",
      "description": "Maavi Games API key (mg_…)",
      "password": true
    }
  ],
  "servers": {
    "maavi-games": {
      "type": "http",
      "url": "https://maavi.nl/api/mcp",
      "headers": {
        "Authorization": "Bearer ${input:maavi-key}"
      }
    }
  }
}
```

For drafts only, `"servers": { "maavi-games": { "type": "http", "url": "https://maavi.nl/api/mcp" } }` is enough.

### Kiro

Powers panel → Add Custom Power → Import power from GitHub, and give
`https://github.com/ThimoDEV/maavi-games-mcp/tree/main/kiro-power`.

## API keys

Make a key in Maavi Games under Account → API keys. It acts as you, so keep it private and
delete it when you stop using it. Calls without a key are limited per address.

## REST API

The same actions are available as JSON over HTTPS, described in
[OpenAPI 3.1](https://maavi.nl/api/v1/openapi.json).

## Privacy, terms and support

- Privacy policy: https://maavi.nl/legal/privacy
- Terms: https://maavi.nl/legal/terms
- Support: contact@maavi.nl

## License

The contents of this repository are released under the [MIT License](LICENSE). The Maavi Games
service itself is covered by its [terms](https://maavi.nl/legal/terms).
