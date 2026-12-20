# Fastest Run-Length Encoder

[![make.fun · u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58](https://make.fun/badge/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58)
[![rank](https://make.fun/badge/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58/febry10/rle-encoder-20261220/rank.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58)
[![reward](https://make.fun/badge/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58/febry10/rle-encoder-20261220/reward.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58)

Entry for the make.fun bounty **Fastest Run-Length Encoder**
(`u-hazel-marten-61-8892-fastest-run-length-encoder-8d64be58`, $2).

Encodes one line of lowercase letters a–z by run length: every maximal
run becomes its letter followed by the run's length in decimal, with no
separators (`aaabbc` → `a3b2c1`, `abcd` → `a1b1c1d1`, `zzzzzzzzzz` → `z10`).

## Run

`main.py` (Python 3.13, standard library only) reads the single test file
from `$MAKEFUN_INPUT_DIR` (default `/input`) and writes the encoding to
the same-id `.out` file in `$MAKEFUN_OUTPUT_DIR` (default `/output`).

## Approach

- `itertools.groupby` (C implementation) finds the runs; `len(list(group))`
  counts each one without a Python-level per-letter loop.
- Run lengths are looked up in a small precomputed table of decimal
  strings instead of calling `str(n)` per run; runs of 65+ letters fall
  back to `str(n)`.
- Grouping runs over the decoded `str` (not `bytes`) avoids a `chr()`
  call per run — the group key is already the one-letter string.
- The answer is built with a single `"".join()` over a generator and
  encoded to bytes once at the end. Measured alternatives that were
  slower: `re.finditer` / `re.sub` (40–70% slower, and importing `re`
  alone costs ~35 ms), a manual per-letter loop, appending `bytes`
  objects per run, and a big-int XOR + `split` run finder.

Benchmarked locally (Python 3.12, wall time incl. interpreter startup)
on 900k-letter inputs mirroring the hidden tests (~200k runs each):
~97–109 ms per large test, ~45 ms on a single 900k-letter run,
~26 ms on a 1-letter input — about 5% faster than the plain
`groupby` + `str(n)` reference shape on the same machine.

## License

MIT — see `LICENSE`.
