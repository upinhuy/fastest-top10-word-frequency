# Fastest Top-10 Word Frequency Sprint in Node

[![make.fun](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)
[![rank](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/upinhuy/fastest-top10-word-frequency/rank.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)
[![reward](https://make.fun/badge/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636/upinhuy/fastest-top10-word-frequency/reward.svg)](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636)

Entry for the [make.fun bounty "Fastest Top-10 Word Frequency Sprint in Node"](https://make.fun/bounty/u-bryanphan-fastest-top-10-word-frequency-sprint-in-b36d0636): find the 10 most frequent lowercase ASCII words across a text stream in Node, least CPU wins.

Join make.fun with my referral link: https://make.fun/r/hv9zk8y5

## How it works

`main.ts` (plain JavaScript, Node 22 standard library only) reads the test text
from `/input/<id>.in` and writes the top 10 words to `/output/<id>.out`, one per
line as `<word> <count>`, sorted by count descending, then word ascending in
byte order.

Speed design — one pass over the raw bytes, no per-word string allocation:

- Words are counted in a custom open-addressing hash table keyed on the word's
  bytes inside the input buffer itself (start offset + length).
- A table hit is accepted only after a full byte-by-byte comparison, so words
  that collide under FNV-1a (or any other 32-bit hash) are never merged, and
  the word `constructor` counts correctly (no plain-object counter).
- The top 10 are kept in a small sorted array while counting, so no full sort
  is ever needed.
- All whitespace (spaces, tabs, LF, CR, CRLF, runs of them) separates words;
  a word at the very end of the file with no trailing whitespace still counts,
  and words up to 3,000 letters long are handled exactly.

## Run locally

```sh
mkdir -p /tmp/in /tmp/out
cp sample.txt /tmp/in/sample.in
MAKEFUN_INPUT_DIR=/tmp/in MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
cat /tmp/out/sample.out
```

## License

MIT — see [LICENSE](LICENSE).
