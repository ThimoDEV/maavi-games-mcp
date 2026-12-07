---
name: make-prize-game
description: Make a branded prize wheel, scratch card or memory game with Maavi Games for a booth, café, shop or launch, then publish it and add it to a website. Use when the user asks for a prize wheel, spin-the-wheel, scratch card, memory game, booth game or giveaway game.
---

# Make a prize game with Maavi Games

## How the games work

Every play gets a reward and nothing is random. The owner lists the rewards in order with how
many there are of each, and each player gets the first one still in stock. Games are free to
enter. So never describe a game as a lottery, a draw, a sweepstake or a chance to win, and never
ask players to pay.

## Step 1: Ask what you need

- What it is for: trade-show booth, café table, shop opening, website
- The business name and its website
- The rewards, and how many there are of each

If you are not sure which kind of game fits, call `list_templates`.

## Step 2: Make the draft

Call `create_game_draft` with:

- `template`: `wheel`, `scratch` or `memory`
- `organiser`: the business name (players see "Promotion by …")
- `website`: the business's site, so its logo and colours are used
- `prizes`: the rewards in the order they are given. Put a limited top reward first, with its
  `limit`, and end with one without a limit, such as a discount, so every player gets
  something. Rewards listed below one without a limit are never given.

Everything left out comes from the template. No API key is needed.

Check `missing` and `warnings` in the answer and fix what they name.

## Step 3: Hand over the link

Give the user the `editUrl`. They can play the game there, change anything and publish it free
with their email. Nothing is public until they do.

## Step 4: Change it

When they ask for changes, call `update_game_draft` with the `draftId` and only the fields that
change. `prizes` replaces the whole list. The `editUrl` stays the same.

## Step 5: Publish and embed (needs the API key)

Only when the server has the owner's API key:

1. `save_draft_to_account` with the `draftId`.
2. Ask the user whether to publish. After a clear yes, call `publish_game` with the `gameId`
   and `confirm: true`.
3. The answer has the play link, a QR code and an embed code. To put the game on the user's
   site, paste the embed code into the page they choose, unchanged.

If a tool says it needs the owner's API key, tell the user to make one under Account → API keys
in Maavi Games and add it to this power's server as an `Authorization: Bearer mg_…` header, or
to publish from the `editUrl` instead.

## Step 6: Results

`get_game_results` gives plays, wins and leads per day and per source (link, QR, embed, kiosk).
It gives counts only. Players' email addresses are in the owner's dashboard.

Call `end_game` only when the user asks to stop a game for good, and confirm first: it can't be
undone.
