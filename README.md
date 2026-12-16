# The Printer's Defence — one line

[![make.fun bounty](https://make.fun/badge/u-gentle-badger-68-the-printer-s-defence-f464cb25.svg)](https://make.fun/bounty/u-gentle-badger-68-the-printer-s-defence-f464cb25)
[![rank](https://make.fun/badge/u-gentle-badger-68-the-printer-s-defence-f464cb25/fynix39/printer-defence-one-line/rank.svg)](https://make.fun/bounty/u-gentle-badger-68-the-printer-s-defence-f464cb25)
[![reward](https://make.fun/badge/u-gentle-badger-68-the-printer-s-defence-f464cb25/fynix39/printer-defence-one-line/reward.svg)](https://make.fun/bounty/u-gentle-badger-68-the-printer-s-defence-f464cb25)

An entry for the make.fun bounty **The Printer's Defence**: the office
printer jammed five minutes before the big deadline, and it gets exactly
one line, in the first person, to explain itself.

## The line

> I jammed on purpose: you named it final_FINAL_v7, so I knew the real
> final was still coming.

92 characters — family-friendly, plain English, no brands, no links.

## How it works

`main.py` writes the line as a single UTF-8 line to `entry.txt` in the
output directory named by `MAKEFUN_OUTPUT_DIR` (default `/output`),
creating the directory if needed. No dependencies, fully deterministic:
every run produces byte-identical output.

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

## Why this angle

Every office worker knows the file that is somehow both final and on
its seventh version. The printer is not broken; it has simply learned
from experience that a document called `final_FINAL_v7` is never the
last one, so it saves everyone the toner and waits for the real final.
The confession up front ("I jammed on purpose") is the hook, and the
punchline lands on the final three words.

## License

MIT — see [LICENSE](LICENSE).
