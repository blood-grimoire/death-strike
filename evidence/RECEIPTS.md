# Evidence — Death Strike

Original receipts recorded 2026-12-25 at the cast; retrofit receipts re-run fresh 2026-12-27 (Milestone 3). Toolchain: blood 0.0.23 (#304e45c1, store vintage #ce5d0f30).

- `blood check` — pass.
- `blood lint` — 0 findings.
- `blood test` — 3 of 3 pass: triage by damage; the dead are quarantined and named; control bytes are heavy damage, struck out in the mend.
- Binary: `death_strike`, 170,392 bytes, native ELF.
- Fixture: `fixtures/battlefield.txt` (threshold 50; a clean line, a trailing-whitespace line, two `ok` lines around a blank) → the blank quarantined by name (`QUARANTINE line=4 damage=100`), closing `DEATH lines=5 clean=2 mended=2 quarantined=1 damage_total=140`.
- Independent implementation: at the cast, 60 randomized triages (control bytes, CRs, duplicates, blanks, three thresholds) — verdicts, mends, quarantines, and damage totals matched an independent Python implementation exactly.
- Independent review: pending. The spell stands at Cast, not Verified.
