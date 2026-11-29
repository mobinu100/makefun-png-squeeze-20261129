# makefun-png-squeeze-20261129

[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![Rank](https://make.fun/badge/png-squeeze-01-run-20261127/mobinu100/makefun-png-squeeze-20261129/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![Reward](https://make.fun/badge/png-squeeze-01-run-20261127/mobinu100/makefun-png-squeeze-20261129/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

A lossless PNG re-encoder for the [make.fun "Squeeze screenshots into the smallest PNG" bounty](https://make.fun/bounty/png-squeeze-01-run-20261127). One program, `main.ts`, answers all 8 screenshots of a set in one run: it decodes each stored RGBA PNG, picks the smallest exact form (palette, grey, grey+alpha, RGB or RGBA, with a tRNS key when there is a single transparent value), picks each row's filter by minimum-sum, fewest-pairs and brute-force deflate cost, screens candidates with zlib level 6, then re-compresses the winner with zlib level 9 (default and filtered strategies) and with a block-split deflate (a fresh Huffman tree every 128 KiB via `Z_SYNC_FLUSH`).

## Run it

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

Pure Node.js built-ins, no dependencies, no network, no randomness, no clock reads: two runs write byte-identical outputs.

## How it works

- **Form reduction.** Screenshots are mostly flat colour, grey, or rich colour with transparency, so the exact colour type matters more than anything else: a palette image with at most 256 colours is written as colour type 3 (one byte per pixel), a grey image as type 0, and an image with a single transparent value keeps its alpha in a short `tRNS` chunk instead of a full alpha channel. Palette entries are tried in three orders (by frequency, by luminance, by first appearance), transparent entries first.
- **Filter choice.** Every row gets one of the five PNG filters. Fixed filters, the minimum-sum heuristic, the fewest-distinct-pairs heuristic and brute force (each filter actually deflated at level 4 against the previous 32 KiB) are all screened, and the smallest wins.
- **Deflate.** The winner is re-compressed at zlib level 9 with the default and filtered strategies, and with a block-split stream that starts a fresh Huffman tree every 128 KiB while the LZ77 window carries across chunks. The smallest of the four streams is written. Output chunks are only `IHDR`, `PLTE`, `tRNS`, `IDAT` and `IEND`, bit depth 8, never interlaced, exactly as the checker reads.

## Practice set score

709,078 out of 1,000,000 on the kit practice set (8/8 answered, house baseline fixed-paeth scores 420,399 on the same set), in about 17 seconds of the 60-second wall.
