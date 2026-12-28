# Death Strike — agent brief

You call this spell by piping a declared triage to the binary `death_strike`. You never modify the spell.

## Call

```
death_strike < battlefield.txt     # first line: strike: threshold=<n> (default 50)
```

## Output

The surviving lines, one `QUARANTINE line=<n> damage=<d>` per quarantined line, and the closing `DEATH lines=<n> clean=<c> mended=<m> quarantined=<q> damage_total=<t>`.

## Rules for the caller

- Quarantined lines are named, not deleted from the record: keep the QUARANTINE lines with the output you present.
- The threshold is yours to declare and the verdicts move with it. State the threshold when you report the triage.
- Damage is the spell's scoring, not a judgment of meaning. A clean verdict means undamaged by the five measures, nothing more.
