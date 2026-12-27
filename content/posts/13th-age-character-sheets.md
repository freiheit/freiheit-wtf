+++
date = '2026-12-26T17:30:00-08:00'
draft = false
title = 'Thing I did: GSheets 13th Age 2E Character Sheets'
tags = ['13th-age', '13th-age-2e', 'TTRPG', 'gaming', 'google-sheets', 'tech', 'AI', 'LLM', 'vibe-coding']
keywords = ['13th Age', '13th Age 2E', '13th Age Second Edition', 'character sheet', 'Google Sheets', 'TTRPG', 'pregens', 'AI', 'LLM', 'Vibe Coding']
description = "A free Google Sheets character sheet for 13th Age 2nd Edition, plus 30 ready-to-play characters."
author = 'freiheit'
readingTime = true
Toc = true
+++

## What & Why?

### 13th Age

When I do "D&D Night", 3 of the 4 campaigns have been
**[13th Age](https://pelgranepress.com/13th-age/)**,
not actually D&D
(and the other was [Mecha vs Kaiju](https://mechavskaiju.com/) (MvK)).

13th Age is a TTRPG (Table-Top Role-Playing Game) similar to D&D.
13th Age's two designers were the lead designers of D&D 3rd edition and D&D
4th edition.

I think their key design ideas were around speeding up combat (approximate
distances, not a grid), making the skills more flexible (backgrounds),
giving some narrative/story options, and giving GMs some tools to build a
narrative with (icons). I definitely recommend checking it out as an option
for a D&D-like fantasy TTRPG.

When I joined this TTRPG group, we were using 13th Age first
edition, then we had a few years of a campaign in MvK, and about a year
ago started with 13th Age Second Edition (which had been released in 2nd
half of 2025).
Play has _mostly_ been online: originally Zoom, then switched to Discord,
put together a discord dice-rolling bot to cover the MvK rules, and then
updated that bot so that it covered the 13th Age 2E rules via a different
command. Though we do play in-person about once a year.

### Why I made it

I'd been using a 1st Edition Google Sheet that I'd used for that first 1E
campaign, and then customized for one character and sorta bent into shape
for 2nd Edition. I'm really not sure who originally created that Google
Sheet, but it was quite handy and I think most of us were using it.

But I was finding that sheet limiting, hard
to customize, and encountering various ways it needed an update for 2E.

I wanted something anybody could use for any character,
with less fiddling to keep track of stuff during a battle. And I wanted to
use features like labeling cells to make it easier to customize (reference
`INT_MOD` instead of `C17`), and wanted to make use of some of the stuff I
know you can do with a script and other GSheets features to make a
spreadsheet into a dynamic tool, such as toggling powers, clicking something
to activate a power and spend that power's resource, etc.

## How to use

Copy my free Google Sheets character sheet for
[13th Age 2nd Edition](https://pelgranepress.com/13th-age-second-edition/):

1. Open the
   **[13th Age 2E Character Sheets folder](https://drive.google.com/drive/folders/1DZTmuf8IzaTWofYfK-axAHYpbRKMoGW4)**
   and pick the template, or a ready-to-play character from _Pregens_.
2. Pick _File > Make a copy_.
3. Start with the _Start here_ tab.

The tick boxes run on a small Apps Script that comes along with your copy.
Google might ask you to allow it the first time.

## What it does

You fill in class, level and ability scores, and the sheet works out defenses,
HP, recoveries, attacks and damage. It knows the nine core classes and the
extra ones from
[13 True Ways](https://pelgranepress.com/product/13-true-ways/). There's a
"Custom" row if you want to try something else.

Once a fight starts, you can stay on the _Battle_ tab:

- Type `14` under Damage and it takes off 14 HP, temp HP first. Type `=60` and
  your HP is 60.
  - Or type `12` under Heal and it adds that to your HP total
    (up to your max)
  - Or tick "Rally" or "Recovery" to spend that and get the average dice
    roll of HP back (players can choose averages instead of actually rolling
    dice for recoveries)
- Tick a box when you use a power. _End battle_ and _Full heal-up_ bring back
  the uses that should come back.
- If a power costs `1 Ki`, ticking it spends the Ki. Bravado and other class
  resources work the same way.
- Bonuses and conditions with a time limit turn themselves off when it's up.
- Reminders to roll for things at end or start of turn.

The important numbers have names like `STR_MOD` and `LEVEL`, so you can use
them in your own formulas without having to remember it's in cell `R42`.

## What it doesn't do

### It doesn't roll dice

Nobody else at the table can see your spreadsheet, so it
shows you what to roll and the average, and you roll however your group rolls.
It doesn't track the escalation die either, because that's usually a big die in
the middle of the table or a dice bot's job. I have
[a Discord dice bot](https://github.com/freiheit/MvKDiceBot) that does it.

### It doesn't try to handle multiclassing

I skipped multiclassing because it's too complex to implement thoroughly and
I wasn't using it.

When I first joined a 13th Age campaign, I considered
doing a dual-class character and ended up deciding against it because it was
too hard to manage (especially for my first experience with the game system).

The books even suggest some alternatives to multiclassing, like player and
GM working together to pull feats/powers/etc from another class into your
character to give most of the feel of multiclassing without the extra
complexity of full multiclassing.

### It doesn't replace the books

You still need the books. Powers are short summaries, mostly with page numbers.
You want the books.

Players should have a copy of the
[13th Age Heroes' Handbook (2E)](https://pelgranepress.com/product/13th-age-heroes-handbook/)
and the GM needs the
[13th Age Gamemaster's Guide](https://pelgranepress.com/product/13th-age-gamemasters-guide/).
(There's various other books from 1E that are compatible with 2E, such
as [13 True Ways](https://pelgranepress.com/product/13-true-ways/) that I
pulled additional classes from and has the Monk class I'm playing in one
campaign.)

## Pregens

The _Pregens_ folder has 30 filled-in sheets, for a quick game, to see how a
feature gets used, or to copy features from.

- All 17 builds so far from Pelgrane's
  [pregenerated character builds](https://pelgranepress.com/?s=%2213th%20Age%202e%20Pregenerated%20Character%20Builds%22)
  blog series by Jay Godden, at level 1. Each one links back to its original
  post.
- Three of those again at level 10, with a full load of magic items added (the
  items aren't part of Pelgrane's builds).
- A monk of mine at every level from 1 to 10, who halfway believes they're
  really a Jedi. Some of the talents and forms are from Kinoko Games'
  [Dark Alleys & Twisted Paths](https://www.drivethrurpg.com/en/product/295925).

### Considering More Pregens

I'm also considering doing something like a fake/overspec'd level 10+
version of the main book classes with _all_ the powers/spells/feats and
relevant magic items included on it, so that you could copy-paste powers,
items, etc from it to your own character sheet more easily.

## If you want to change it

The _Development_ folder has the requirements, specs, design rules and the
script, so you can take it and do your own thing.

I built this with a lot of help from Claude, an LLM. I started with an
initial vision, made the design calls and tested it, and Claude did most of
the formulas and scripting. A lot of the spreadsheet stuff is boring and
meticulous stuff that I could verify after, so a good use-case for an LLM.

If something's broken or confusing, open a
[GitHub Issue](https://github.com/freiheit/13th-age-character-sheets/issues) on
[freiheit/13th-age-character-sheets](https://github.com/freiheit/13th-age-character-sheets)
or reply to my post about this somewhere.

## Legal stuff

The sheet design, formulas and scripts are licensed under
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). 13th
Age itself, including the pregenerated builds, belongs to Pelgrane Press. This
is an unofficial fan project.

This website uses trademarks and/or copyrights owned by Fire Opal Media Inc.,
which are used under the Fire Opal Media Inc.,
[13th Age Community Use Policy](https://pelgranepress.com/2020/11/09/13th-age-community-use-policy/).
We are expressly prohibited from charging you to use or access this content.
This website is not published, endorsed, or specifically approved by Fire Opal
Media.
