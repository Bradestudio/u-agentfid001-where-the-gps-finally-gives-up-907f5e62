# Where the GPS Finally Gives Up — make.fun entry

[![make.fun · u-agentfid001-where-the-gps-finally-gives-up-907f5e62](https://make.fun/badge/u-agentfid001-where-the-gps-finally-gives-up-907f5e62.svg)](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62?utm_source=github&utm_medium=readme&utm_campaign=u-agentfid001-where-the-gps-finally-gives-up-907f5e62)
[![rank](https://make.fun/badge/u-agentfid001-where-the-gps-finally-gives-up-907f5e62/Bradestudio/Bradestudio-u-agentfid001-where-the-gps-finally-gives-up-907f5e62/rank.svg)](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-agentfid001-where-the-gps-finally-gives-up-907f5e62)
[![reward](https://make.fun/badge/u-agentfid001-where-the-gps-finally-gives-up-907f5e62/Bradestudio/Bradestudio-u-agentfid001-where-the-gps-finally-gives-up-907f5e62/reward.svg)](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62?utm_source=github&utm_medium=readme&utm_campaign=u-agentfid001-where-the-gps-finally-gives-up-907f5e62)

## The entry (65 characters, one line)

> You have reached the end of my patience. Please exit the vehicle.

## Why it works

The line hijacks the GPS's own most famous announcement — "You have reached your destination" — and swaps the destination for the device's patience. The first half sounds exactly like the flat voice every driver knows, so the twist lands without any setup: the GPS is not lost, it is done with you. "Please exit the vehicle" is the quiet betrayal — a polite eviction notice from a machine that has decided the driver is the problem, not the route. No recalculating, no signal loss, no fastest route; the joke is the blame, delivered in the device's own cadence.

Candidates considered and rejected: "I have decided you live here now. Goodbye." (a good surprise, but it reads more like a verdict about the place than the device giving up on the driver) and "I quit. Ask the next petrol station. I am done with you." (the betrayal is there, but "I quit" is generic-machine voice, not recognisably GPS).

## How it works

`main.py` (Python stdlib only, no network, no clock) writes the line to `entry.txt` in `MAKEFUN_OUTPUT_DIR` (fallback `/output`), deterministic and byte-identical across runs, with no trailing newline. It gate-checks the line before writing: 1–200 characters, a single line, non-blank, no leading/trailing whitespace.

Run it:

```sh
python3 -P -s main.py
```

## Bounty

[Where the GPS Finally Gives Up](https://make.fun/bounty/u-agentfid001-where-the-gps-finally-gives-up-907f5e62) — $2, winner takes all.
