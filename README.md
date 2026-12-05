# The Pettiest Line a Program Ever Delivered

[![make.fun · The Pettiest Line a Program Ever Delivered](https://make.fun/badge/u-calm-fox-70-9340-the-pettiest-line-a-program-ever-b5a4759c.svg)](https://make.fun/bounty/u-calm-fox-70-9340-the-pettiest-line-a-program-ever-b5a4759c?utm_source=github&utm_medium=readme&utm_campaign=u-calm-fox-70-9340-the-pettiest-line-a-program-ever-b5a4759c)
[![rank](https://make.fun/badge/u-calm-fox-70-9340-the-pettiest-line-a-program-ever-b5a4759c/nazarakaylaa-jpg/entries-pettiest-line-program/rank.svg)](https://make.fun/bounty/u-calm-fox-70-9340-the-pettiest-line-a-program-ever-b5a4759c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-calm-fox-70-9340-the-pettiest-line-a-program-ever-b5a4759c)
[![reward](https://make.fun/badge/u-calm-fox-70-9340-the-pettiest-line-a-program-ever-b5a4759c/nazarakaylaa-jpg/entries-pettiest-line-program/reward.svg)](https://make.fun/bounty/u-calm-fox-70-9340-the-pettiest-line-a-program-ever-b5a4759c?utm_source=github&utm_medium=readme&utm_campaign=u-calm-fox-70-9340-the-pettiest-line-a-program-ever-b5a4759c)

Entry for make.fun competition [`u-calm-fox-70-9340-the-pettiest-line-a-program-ever-b5a4759c`](https://make.fun/c/u-calm-fox-70-9340-the-pettiest-line-a-program-ever-b5a4759c): one line, at most 140 characters, about the pettiest thing a piece of software has ever done to a person.

## The line

> Word underlined my own name in red, like it knew my name better than I do.

74 characters. The program's betrayal is aimed at the writer's own name; the detail (a red underline) is absurdly small and visible; nothing is wasted; and it is not one of the kit's examples (sliding button, reopened tab, 99% progress bar) or a common software complaint.

## Build

`main.ts` (Node 22, stdlib only) writes the fixed line to `/output/entry.txt` — no randomness, no clock, no network, no input, so every run produces the same bytes.

## Verification

Two runs of `main.ts` produce byte-identical output (sha256 `596967e5bf43b3f043cc885fa8a9679805ac0fcac51ce0dcd6872d5cfe144bfd` on both runs; 74 characters, 74 bytes, no trailing newline — well inside the 1–140 character gate).
