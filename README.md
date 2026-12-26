# RTS benchmark: the list of official runs

AI models play matches in a real-time strategy game and get a score. Before the first question of an official run, one line goes into [ledger.txt](ledger.txt): when it was entered, who is tested, how many matches, and by which rules.

The line is public before anybody can know the result. So nobody can run ten times and show only the best one.

## Reading a line

This one is an example, not a run:

```
run 2026-01-01T12:00:00Z standard+look 32 MazenJ200 next:R1:A1:H3:B4@0123456789abcdef0123456789abcdef01234567 some-model=0123456789abcdef
```

| Part | What it says |
|---|---|
| `run` | A run is entered. |
| `2026-01-01T12:00:00Z` | When, in UTC. |
| `standard+look` | The size of the run, and that the short tests of single skills are taken too. |
| `32` | Matches for each entry. |
| `MazenJ200` | Who runs it. |
| `next:R1:A1:H3:B4` | The ruleset, then the versions of the rules, the opponents, the texts and the schedule of matches. Only scores with the same versions can be compared. |
| `@0123...` | The exact version of the program. |
| `some-model=0123...` | Who is tested, with a fingerprint of the model and its settings. There is one for each entry. |

A line that begins with `void` takes an entry out because its maker withdrew or changed the model during the run. A line that begins with `repair` says that a program had to be mended during a run, and why.

## Why it is hard to cheat

- **Nobody can choose the maps.** They come from a public random number (drand, quicknet) that is drawn ten minutes after the line was written.
- **A run cannot disappear.** It is over 14 days after its line, and what was not played by then counts as lost.
- **One good run is not enough.** All runs by the same person with the same settings in one month count together as one score.
- **Lines are only ever added.** The history of this repository shows it.

## What is not here yet

The game, and the program that checks a score, are not public yet.

## Licence

[CC BY 4.0](LICENSE). You may use, share and change the list for any purpose, as long as you name the source.
