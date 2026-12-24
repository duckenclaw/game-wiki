# How to contribute

You need a GitHub account, and nothing installed.

## Fix or extend a page

1. On the page, click **Edit on GitHub** at the bottom.
2. GitHub offers to make your own copy ("fork"). Accept, and edit the text.
3. Click **Commit changes**, then **Propose changes**, then **Create pull request**.

An automatic check looks at your change within a minute or two. If it finds a problem, it says which
file and what to do. Then I read it, and once I merge it, it's on the site within seconds.

## Write a new mechanic

Mechanics are what this wiki needs most. Red links on the site are pages nobody has written: open
one and click **Write it on GitHub** to get a form that is already set up.

Or create `lib/mechanics/Horse-Riding.md` yourself:

```markdown
---
class: mechanic
title: Horse Riding
category: player-move
aliases: [Mounts]
tags: [traversal]
related: ["[[Fast-Travel]]"]
---
# Definition
What the mechanic is, independent of any game.

# Games
## [[Red-Dead-Redemption-2]]
How this game uses it.
```

`category` is one of `system` (health, resources), `player-move`, `combat`, `companion`,
`environment` or `enemy-behaviour`.

## Say how a game uses a mechanic

Write it in one of two places:

- in the mechanic's file, as `## [[Game-File-Name]]` under `# Games`
- in the game's file, as `## [[Mechanic-File-Name]]` under `# Mechanics`

To only list a mechanic, put `- [[Dash]]` on a line under `# Mechanics` in the game's file. The
mechanic doesn't need a page yet.

## Add an enemy, boss or obstacle

If it has a name or a look of its own in the game, it's one of these; if it's a rule, it's a mechanic.
Create `lib/entities/<Game-File-Name>/<Name>.md`:

```markdown
---
class: enemy            # or boss, obstacle
title: Darkness Mask
game: "[[Neva]]"
mechanics:
  - "[[Burrow-Teleport]]"
variant-of:             # another enemy of the same game, if this is a version of it
---
# Description
# Behaviour
# Counterplay
# Notes
```

All sections are optional. [Neva](lib/games/Neva.md) and [its enemies](lib/entities/Neva) are a good
example to copy from.

## Add a game

Start from [the game template](lib/templates/game-template.md). Only `class` and `title` are needed.
If you add `igdb-id` (the number on the game's page at [igdb.com](https://www.igdb.com)), it helps
avoid duplicates. You don't need to create files for studios or publishers.

## Rules

- **Write it yourself.** Don't copy text from other wikis, reviews or stores. Your text is published
  under [CC BY-SA 4.0](lib/LICENSE.md).
- **Describe, don't review.** Your status, score or opinion of a game doesn't go in a page.
- **File names** use hyphens instead of spaces: `Horse-Riding.md`. The name is also the page's address.
- **Link** with `[[File-Name]]`, or `[[File-Name|other text]]`.
- **Renaming a page?** Add its old name to the header, so old links keep working:
  `former-names: [Old-Name]`
- **Removing a page?** Say why in the pull request. I'll add the `remove page` label, which lets the
  check pass.
- **Markdown only**, no HTML.

## Run the check yourself

Optional. With a clone of your copy of this repo in `game-wiki`, and [Node](https://nodejs.org) 22 or
newer, run this next to it:

```bash
git clone https://github.com/duckenclaw/game-journaling
cd game-journaling
npm install
npm run check -- ../game-wiki
```
