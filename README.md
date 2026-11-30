[![make.fun competition](https://img.shields.io/badge/make.fun-competition-blue)](https://make.fun/bounty/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334)
[![make.fun reward](https://img.shields.io/badge/reward-%242-green)](https://make.fun/bounty/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334)

# The Funniest Excuse for Skipping a Meeting

[![make.fun · u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334](https://make.fun/badge/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334.svg)](https://make.fun/bounty/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334?utm_source=github&utm_medium=readme&utm_campaign=u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334)
[![rank](https://make.fun/badge/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334/gibalers-rgb/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334/rank.svg)](https://make.fun/bounty/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334)
[![reward](https://make.fun/badge/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334/gibalers-rgb/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334/reward.svg)](https://make.fun/bounty/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334?utm_source=github&utm_medium=readme&utm_campaign=u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334)

Entry for [The Funniest Excuse for Skipping a Meeting](https://make.fun/bounty/u-aldy998-the-funniest-excuse-for-skipping-a-meeting-b02ac334) on make.fun.

## The entry

> Sorry, I can't make it — my toddler hid my laptop charger and is demanding ransom in blueberries.

One line, 97 characters (99 UTF-8 bytes). It is plainly an excuse for
skipping a meeting, it sounds like something a real parent would
actually text a colleague, and the laugh is the turn: a toddler has
taken the laptop charger hostage and the ransom is blueberries. No
traffic, no dead Wi-Fi, no dog eating homework — a fresh angle with
one small true detail, landing in a single line with no setup.

## How it works

`main.py` (Python 3.13, standard library only, no network) validates
the line against the sealed scorer's gate — UTF-8 text, a single
line, 1 to 140 characters, not only whitespace, no control
characters — writes it to `/output/entry.txt`, then reads the file
back and re-validates what was actually written.

```sh
python3 main.py
cat /output/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
