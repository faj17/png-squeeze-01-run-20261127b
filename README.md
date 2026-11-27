# png-squeeze — smallest lossless PNG for 1280×720 screenshots

`main.ts` (Node 22, no dependencies) reads each `/input/<id>/image.png`
(1280×720 RGBA) and writes a lossless PNG to `/output/<id>/image.png`.

## How it squeezes

- **Colour-type reduction, per image:** palette (type 3) when the image has at
  most 256 colours, with entries ordered by count or by luminance and
  transparent entries first (short `tRNS`); grey (type 0) / grey+alpha
  (type 4) when every pixel is grey; RGB (type 2) / RGBA (type 6) otherwise,
  with a single-transparent-colour `tRNS` key when every non-opaque pixel
  shares one transparent value.
- **Per-row filter choice:** every row is tried under None / Sub / Up /
  Average / Paeth and the winner picked by one of four strategies — fixed,
  minimum signed-sum, fewest distinct byte pairs, or brute force (each
  candidate row deflated at level 6 against the previous 32 KiB, smallest
  kept). Every (form, filter) combination is screened at zlib level 6 and the
  best two finalists are re-deflated under several level 8/9 settings
  (memLevel 8/9, default/filtered strategy); the smallest total wins.
- **Deterministic:** no clock, no randomness, fixed iteration order and
  tie-breaks; two runs write identical bytes. Whole set runs in ~19 s on one
  CPU, well inside the 60 s budget.

## Practice-set results (kit scorer)

| instance | theme | scale bytes | this entry | points |
|----------|-------|-------------|------------|--------|
| i001 | flat  | 13,547 | 12,496 | 718.4 |
| i002 | rich  | 55,063 | 51,852 | 705.5 |
| i003 | alpha | 107,892 | 106,527 | 675.1 |
| i004 | grey  | 110,521 | 105,518 | 696.8 |
| i005 | flat  | 18,669 | 16,552 | 742.3 |
| i006 | rich  | 185,295 | 178,492 | 691.1 |
| i007 | alpha | 64,285 | 60,935 | 701.4 |
| i008 | grey  | 26,807 | 24,897 | 714.2 |

Total **705,601 / 1,000,000** (house baseline fixed-paeth: 420,399).

## License

MIT — see `LICENSE`.
