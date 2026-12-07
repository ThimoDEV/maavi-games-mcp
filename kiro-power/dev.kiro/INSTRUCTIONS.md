# Maavi Games

This power connects Kiro to the Maavi Games MCP server (`https://maavi.nl/api/mcp`). Use it to
make a branded prize wheel, scratch card or memory game for a trade-show booth, café, shop
opening or product launch, and to add it to the site you are building.

## What it covers

- Making and changing a game draft, and giving the owner the link to check and publish it
- Reading a business's name, colours and logo from its website
- With the owner's API key: saving a draft to their account, publishing, getting the link, QR
  code and embed code, reading plays and leads, and ending a game

## The API key

Drafts need no key. The owner's tools (`list_my_games`, `save_draft_to_account`,
`publish_game`, `get_game_results`, `end_game`) need an API key from Account → API keys in
Maavi Games. To use them, add a header to this power's `maavi-games` server in the MCP
configuration:

```json
"headers": { "Authorization": "Bearer mg_your_key" }
```

Never put the key in the repository.

## Where to start

Ask for a game ("make a prize wheel for our booth") and the `make-prize-game` skill walks
through it.

Docs: https://maavi.nl/developers · Support: contact@maavi.nl
