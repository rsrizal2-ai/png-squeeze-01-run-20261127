# png-squeeze-01 — Squeeze screenshots into the smallest PNG

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/rsrizal2-ai/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/rsrizal2-ai/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

Entry for the make.fun bounty [png-squeeze-01-run-20261127](https://make.fun/c/png-squeeze-01-run-20261127): re-encode each 1280×720 RGBA screenshot losslessly into the smallest valid PNG, in one 60-second run over 8 instances.

Referral: https://make.fun/r/3a433hx8

## Encoder design (`main.ts`, Node 22, stdlib only)

The house baseline (fixed-paeth 1.0.0) writes every image as RGBA with a fixed Paeth filter at zlib level 9. This entry beats it with three orthogonal wins:

1. **Colour-type reduction.** Each image is analysed once (opacity, greyness, exact colour count):
   - ≤256 colours → palette (colour type 3), transparent entries first so `tRNS` stays short; two palette orders (by count, by luminance) are tried.
   - All-grey → grey (type 0) or grey+alpha (type 4).
   - Fully opaque → RGB (type 2) instead of RGBA.
   - A single fully-transparent colour value used by no opaque pixel → type 0/2 with a `tRNS` key instead of an alpha channel.
   Every form is lossless, including the colours of fully transparent pixels.
2. **Per-row filter search.** For each form, the filtered stream is built several ways: an adaptive per-row choice by minimum sum of absolute signed filtered bytes, plus fixed None/Sub/Up/Average/Paeth streams. Large streams are screened with zlib level 6 and the best two are re-deflated at level 9; small streams (palette/grey) go straight to level 9.
3. **DEFLATE screening.** Final candidates are deflated with `zlib` level 9, memLevel 9, under both the default and `Z_FILTERED` strategies; the smallest complete file (IDAT bytes plus PLTE/tRNS chunk overhead) wins.

Output is deterministic: fixed candidate order, first candidate wins ties, no clock or randomness is read.

## Practice results (kit practice set, kit scorer)

| Entry | Practice score |
|---|---|
| This entry | **698,117** |
| House baseline (fixed-paeth 1.0.0) | 420,399 |

All 8 practice instances decode pixel-exact (`passed: 1, answered: 8`), two consecutive runs produce byte-identical outputs, and the full set encodes in ~14 s of CPU time (budget: 60 s wall).

## Licence

MIT — see `LICENSE`.
