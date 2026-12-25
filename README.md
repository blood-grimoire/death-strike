<p align="center"><img src="assets/logo.png" alt="Death Strike" width="280"></p>

# Death Strike

**Status:** ✅ CAST — built and verified 2026-12-25
**Capabilities:** `std.sys.Stdio` only — it heals what it is handed.

Rune Tap mends bruises; Death Strike triages the battlefield. It scores every line's damage, and **the heal scales with the damage**: lightly wounded lines are mended and returned to the line, the mortally wounded are quarantined — named in the report, never silently dropped — and the clean pass untouched.

Damage points: control byte **+50** each (capped +100) · carriage return **+10** · trailing whitespace **+10** · duplicate of an earlier line **+30** · blank line **100**. Verdicts at the declared threshold (`strike: threshold=<n>`, default 50): 0 clean · 1..T mended · above T quarantined.

```
DEATH lines=11 clean=4 mended=5 quarantined=2 damage_total=310
```

## Receipts (2026-12-25)

- `blood check` ok · `blood lint` 0 findings · `blood test` **3/3**
- Cross-check: **60 randomized triages** (control bytes, CRs, duplicates, blanks, three thresholds) — verdicts, mends, quarantines, and damage totals match an independent Python implementation exactly
- Build truth, same lesson Rune Tap taught, applied up front this time: damage scoring runs on byte-split lines, because `lines()` would hide the very `\r` damage being scored

## The law

Blood is early pre-alpha: no backward compatibility before 1.0, an ownership checker with known gaps, unaudited cryptography/TLS. Everything in this org is **laboratory work** — no keys, no payments, no production, no real secrets. Claims are only what the receipts show.
