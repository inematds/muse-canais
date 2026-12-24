# muse-canais

[![muse-canais](guia/assets/banner-en.jpg)](https://inematds.github.io/muse-canais/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 English · 🇪🇸 [Español](README.es.md)**

📖 **User guide (landing + step by step):** **https://inematds.github.io/muse-canais/guia/en/**

## What it is

muse-canais looks at your YouTube channels and shows which recent videos are performing well above each channel’s norm. It’s for people who publish a lot and want to repeat what works instead of guessing. It reads each channel’s public feed (the 15 most recent videos, with views), calculates how many views per hour each video gets, and compares that with a typical video from the same channel. Videos that exceed 2 times the norm become “winners” and, if you ask, turn into 8 new video ideas. It only requires Python 3; ideas use Claude Code through the subscription.

## Use

```bash
git clone https://github.com/inematds/muse-canais ~/projetos/muse-canais
cd ~/projetos/muse-canais
python3 muse.py --atualiza-canais --dry   # discovers the channels and only displays them
python3 muse.py --ideias                  # saves a report + 8 ideas
```

Report: `~/projetos/output/muse-canais/<data>/muse.md` (and `muse.json`).

| Option | Does |
|---|---|
| `--ideias` | 8 new ideas based on the winners (and that day’s radar-pautas topics, if any) |
| `--n 12` | number of ideas |
| `--limiar 3` | how many times above the channel’s norm to qualify as a winner (default 2) |
| `--canais lives1,lives11` | only these channels |
| `--atualiza-canais` | rereads the channel list from yt-pubx (name and address only) and discovers each channel’s public ID |
| `--dry` | only prints |

**Channels:** `canais.json` (key, name, address, public ID). At INEMA it is created from yt-pubx; elsewhere, write it by hand:
`{"meucanal": {"nome": "Meu canal", "url": "https://www.youtube.com/@meucanal", "id": "UC…"}}` (get the ID with `python3 -c "import muse; print(muse.resolver_id('https://www.youtube.com/@meucanal'))"`, run in the project folder; `--atualiza-canais` only works if you use yt-pubx).

## How the calculation works

- **Speed** = views ÷ hours since publication. Starting with the 2nd run, the history (`estado/historico.jsonl`) also stores the increase between runs.
- **Channel norm** = median speed of videos older than 6 h, with a floor of 0.5 per hour (a nearly inactive channel doesn’t inflate the result).
- **Winner** = 2× the norm or more, between 6 h and 30 days old, with 50+ views.

## How much it costs

The guide and the kit are free, and the winners report comes out without paying anything. Only the new ideas require a subscription that includes Claude Code: check the price on the official site. The kit doesn't use a paid key; the ideas count against your plan's limit.

- **🧠 AI:** Only with the --ideias option: Claude Code reads the winners' titles and numbers and proposes 8 new videos. It's one request per run, within your plan's limit.
- **⚙️ Software, no AI:** The Python script reads the channels, calculates each video's view velocity, finds the winners, and saves the report. It doesn't use any AI.
- **🔌 External service:** Only YouTube's pages and public feed, over the internet. It's free, with no login and no key.

## What’s in the kit

This kit helps you find out which recent videos on your YouTube channels are performing above the norm and repeat what works instead of guessing. Here’s what you get:

**The main pieces**

- **[Channel reader](muse.py)**: reads each channel's public feed and pulls the 15 most recent videos, with title, date, and view counts.
- **[Winner detector](muse.py)**: compares each video with its own channel's norm and shows up to 15 that exceed 2 times that pace.
- **[Idea generator](muse.py)**: asks Claude Code for 8 ideas based on the winners, with title, hook, reason, format, and channel.
- **[Daily report](muse.py)**: saves the winners, each channel's best recent video, and the ideas, if you asked for them, in a dated text file.

**What's included**

- **[Channel list](canais.json)**: stores each channel's name, address, and public ID; it comes with INEMA's channels, and you swap in your own.
- **[Instructions for your AI (in Portuguese)](SKILL.md)**: teaches Claude Code to run the program and show winners and ideas for you to choose from.
- **[Daily schedule](systemd/)**: runs the analysis with ideas every day at 8 a.m. on a Linux computer; it comes turned off, and you turn it on if you want.

## The process, from start to finish

🧠 session with Nei · ⚙️ script/timer · 🤖 `claude -p` (subscription)

| # | Step | Command / what happens | Who |
|---|---|---|---|
| 1 | Channels | `muse.py --atualiza-canais` reads the name and address from yt-pubx and discovers the public ID | ⚙️ |
| 2 | Reading | each channel’s public RSS feed (15 videos, views) | ⚙️ |
| 3 | Calculation | speed, channel norm, winners; history in `estado/` | ⚙️ |
| 4 | Ideas | `--ideias`: 8 new videos in the winners’ style (+ radar topics) | 🤖 |
| 5 | Choice | Nei chooses which ideas become videos | 🧠 |
| 6 | Daily run (optional) | `systemd/muse-canais.timer` at 08:00 — **disabled by default** | ⚙️ |

## Limitations

- The public feed only provides each channel’s 15 most recent videos and doesn’t include watch time or retention.
- Feed view counts may lag YouTube Studio by several hours.
- Ideas use only titles and numbers: each new video’s content needs its own source.

License: MIT.