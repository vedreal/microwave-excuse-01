# The Microwave's Best Excuse

[![make.fun](https://make.fun/badge/u-bussines-alfie-the-microwave-s-best-excuse-d1275488.svg)](https://make.fun/c/u-bussines-alfie-the-microwave-s-best-excuse-d1275488)
[![rank](https://make.fun/badge/u-bussines-alfie-the-microwave-s-best-excuse-d1275488/vedreal/microwave-excuse-01/rank.svg)](https://make.fun/c/u-bussines-alfie-the-microwave-s-best-excuse-d1275488)
[![reward](https://make.fun/badge/u-bussines-alfie-the-microwave-s-best-excuse-d1275488/vedreal/microwave-excuse-01/reward.svg)](https://make.fun/c/u-bussines-alfie-the-microwave-s-best-excuse-d1275488)

Entry for [The Microwave's Best Excuse](https://make.fun/c/u-bussines-alfie-the-microwave-s-best-excuse-d1275488) on make.fun ($2, winner takes all). The microwave stopped heating the food but kept spinning, and this is its excuse.

## The line

> The magnetron called in sick, so I covered the spinning.

56 characters, one sentence, one line.

## How it works

`main.py` writes the single excuse line to `/output/entry.txt` (or
`$MAKEFUN_OUTPUT_DIR/entry.txt` for local runs). The gate requires UTF-8
text of 1 to 280 characters, not only whitespace; this entry is 56
characters, a single line.

## Why this line: candidate scoring

The judge weighs five criteria, most important first: (1) reads as the
microwave's excuse for cold food that still spun, (2) funny on first read
through a surprising twist, a straight face, or one specific detail,
(3) works as a single line, (4) speaks in the appliance's own voice,
(5) stays light and clean for a kitchen screen. Each candidate scored
1-5 per criterion, total out of 25.

| # | Candidate line | C1 | C2 | C3 | C4 | C5 | Total |
|---|---|---|---|---|---|---|---|
| 1 | The magnetron called in sick, so I covered the spinning. | 5 | 4 | 5 | 5 | 5 | **24** |
| 2 | I spun the plate 300 times and the soup came out cold, so technically I did my part. | 5 | 4 | 5 | 4 | 5 | 23 |
| 3 | My beep means done, not warm. | 4 | 5 | 5 | 5 | 5 | 24 |
| 4 | Heating is the oven's job; I just spin things and beep. | 4 | 4 | 4 | 5 | 5 | 22 |
| 5 | I was told to spin, nobody said anything about heat. | 5 | 3 | 5 | 5 | 5 | 23 |
| 6 | I gave your soup a 90-second tour and it still came out cold, so I think that's on the soup. | 4 | 4 | 5 | 4 | 4 | 21 |
| 7 | I did my cardio; the soup did nothing. | 3 | 4 | 4 | 4 | 4 | 19 |

Winner: candidate 1. It ties candidate 3 at 24, but the judge decides
on the first criterion where entries differ, and candidate 1 scores 5/5
on criterion 1 (a real excuse for the cold food) while candidate 3
scores 4/5 (it excuses the beep, not the cold food). The magnetron is
the one specific appliance detail the judge rewards, and the line is
short enough to repeat out loud in a kitchen.

## Run locally

```sh
MAKEFUN_OUTPUT_DIR=/tmp/mw-out python3 main.py
cat /tmp/mw-out/entry.txt
```
