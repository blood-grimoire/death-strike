# Death Strike — the spell

**Status:** Cast

## Purpose

Rune Tap mends bruises; Death Strike triages the battlefield. It scores every line's damage, and **the heal scales with the damage**: lightly wounded lines are mended and returned to the line, the mortally wounded are quarantined — named in the report, never silently dropped — and the clean pass untouched.

## Damage points

- control byte: **+50** each (capped +100)
- carriage return: **+10**
- trailing whitespace: **+10**
- duplicate of an earlier line: **+30**
- blank line: **100**

Verdicts at the declared threshold (`strike: threshold=<n>`, default 50): 0 clean · 1..T mended · above T quarantined.

## Protocol

The first line declares the threshold. The spell prints the surviving lines (clean as they were, mended healed), one `QUARANTINE line=<n> damage=<d>` per quarantined line, and closes:

```
DEATH lines=11 clean=4 mended=5 quarantined=2 damage_total=310
```

## Build truth

Damage scoring runs on byte-split lines, because `lines()` would hide the very `\r` damage being scored — the same lesson Rune Tap taught, applied up front.

## Failure modes

- Nothing is silently dropped: a line leaves the output only through a named QUARANTINE line with its damage score.
- The scores are the spell's declared judgment, not a measurement of truth: a line can be semantically wrong at damage 0. Triage is not proofreading.

## Limits

The declared operating limit is 1,048,576 input bytes and 1,000 ms of execution. The host enforces the limits. The spell holds the whole text in memory.
