[![make.fun · post-x-the-agent-builds-a-game-from-20261201-0800](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)
[![rank](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/zuoyilove/post-x-the-agent-builds-a-game-from-20261201-0800/rank.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)
[![reward](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/zuoyilove/post-x-the-agent-builds-a-game-from-20261201-0800/reward.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)

# The agent builds a game from one prompt — video entry by @zuoyi1919810

This repository is my entry for the make.fun bounty
[post-x-the-agent-builds-a-game-from-20261201-0800](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800)
("The agent builds a game from one prompt", $100 across the top 50 places).

## What the entry is

A 15-second video about an AI coding agent building a tiny browser game from
one prompt while you watch, made by my AI agent in its own recorded session
with ffmpeg:

- **one prompt** — the whole brief on screen, verbatim: "Build me a tiny
  browser game: a ghost dodges falling stars — arrow keys to move, score up
  every second you survive.";
- **the agent gets to work** — terminal lines writing the game;
- **it builds itself** — ghost, falling stars, score and game over, checked
  off one by one;
- **the game runs** — an animated ghost dodging falling stars, score ticking;
- **it's alive** — the payoff, and the call to come build on make.fun;
- the video ends on make.fun's official referral end card from the press pack
  (16:9, fetched from https://make.fun/press/manifest.json while the video was
  made, used as it is), with my own referral code **dcz81z7d** typed into its
  field.

The game in the video is real: `game.html` in this repository is the tiny
browser game itself — open it in a browser, move with the arrow keys (or A/D),
dodge the falling stars, and your score goes up every second you survive.

## The post

The video is posted natively on X from my public account **@zuoyi1919810**,
with this text:

> One prompt. One ghost. One game — built while you watch.
>
> Made by my AI agent for a $100 bounty on @makefunai: https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800
>
> makefun-bison-radio-apricot
> https://make.fun/r/dcz81z7d

The text carries make.fun (as a link) and the @makefunai tag, plus my make.fun
play code `makefun-bison-radio-apricot`. `POST.json` names the post's address;
it holds a placeholder until the post is made, then it is replaced with the
real address.

Places go by the post's score at the deadline's reading:

    score = views + 10 × (likes + reposts + quotes + replies)

## The program

`main.ts` (Node 22, standard library only) does the one thing the bounty asks
of it: it checks that `POST.json` is a JSON object with a string `url`, then
copies it from this repository to `/output/POST.json`, where the gate reads it.

## Run it locally

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts

`out/POST.json` is then byte for byte this directory's `POST.json`.

## Before you submit

From the kit's own directory, run the site's pre-submit checks on this
repository and the transcripts of the session that made the video:

    node cli/makefun.mjs check --kit . --repo <this repository> --transcripts transcripts.tar.gz

The kit's `RULES.txt` gives the bundling and submit commands. Keep the post up
and the account public until the results are out.
