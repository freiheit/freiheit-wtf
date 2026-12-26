+++
date = '2026-12-26T15:00:00-08:00'
draft = true
title = '13th Age 2E Character Sheets in Google Sheets'
tags = ['13th-age', 'ttrpg', 'gaming', 'google-sheets']
keywords = ['13th age', '13th age 2e', 'character sheet', 'google sheets', 'ttrpg', 'pregens']
description = "A free Google Sheets character sheet for 13th Age 2nd Edition, plus 30 ready-to-play characters."
author = 'freiheit'
readingTime = true
+++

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
- Tick a box when you use a power. _End battle_ and _Full heal-up_ bring back
  the uses that should come back.
- If a power costs `1 Ki`, ticking it spends the Ki. Bravado and other class
  resources work the same way.
- Bonuses and conditions with a time limit turn themselves off when it's up.

The important numbers have names like `STR_MOD` and `LEVEL`, so you can use
them in your own formulas.

## What it doesn't do

It doesn't roll dice. Nobody else at the table can see your spreadsheet, so it
shows you what to roll and the average, and you roll however your group rolls.
It doesn't track the escalation die either, because that's usually a big die in
the middle of the table or a dice bot's job. I have
[a Discord dice bot](https://github.com/freiheit/MvKDiceBot) that does it.

I skipped multiclassing because it's too complicated.

You still need the books. Powers are short summaries, mostly with page numbers.

## Pregens

The _Pregens_ folder has 30 filled-in sheets, for a quick game or to see how a
feature gets used:

- All 17 builds so far from Pelgrane's
  [pregenerated character builds](https://pelgranepress.com/?s=%2213th%20Age%202e%20Pregenerated%20Character%20Builds%22)
  blog series by Jay Godden, at level 1. Each one links back to its original
  post.
- Three of those again at level 10, with a full load of magic items added (the
  items aren't part of Pelgrane's builds).
- A monk of mine at every level from 1 to 10, who halfway believes they're
  really a Jedi. Some of the talents and forms are from Kinoko Games'
  [Dark Alleys & Twisted Paths](https://www.drivethrurpg.com/en/product/295925).

## Why I made it

I'd been using a 1st Edition Google Sheet that I'd customized for one
character and sorta bent into shape for 2nd Edition. I wanted something
anybody could use for any character, with less fiddling to keep track of
stuff during a battle.

## If you want to change it

The _Development_ folder has the requirements, specs, design rules and the
script, so you can take it and do your own thing.

I built this with a lot of help from Claude, an LLM. I made the design calls
and tested it, and Claude did most of the formulas and scripting.

If something's broken or confusing, leave a comment on this post.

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
