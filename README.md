# PNG Squeeze

[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/isnames2/png-squeeze-01-run-20261127-2/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/isnames2/png-squeeze-01-run-20261127-2/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

A lossless PNG squeezer: it re-encodes each 1280×720 RGBA screenshot as the
smallest pixel-exact PNG it can find. Node 22 standard library only.

`main.ts` reads every `/input/<id>/image.png` and writes
`/output/<id>/image.png`. For each image it analyses the pixels — opaque?
grey? at most 256 colours? a single transparent key? — then tries the forms
that hold it exactly (palette in count or luminance order, grey / grey+alpha,
RGB / RGBA, with a tRNS key when one transparent value is the only
non-opaque colour) and, for each form, the filter choices (fixed 0–4,
minimum-sum, fewest-pairs, brute force per row), screening each by zlib
level 6 and keeping the best. The winner is re-compressed at zlib level 9
(memLevel 8 and 9, default and filtered strategies) and the smallest file
is kept. Everything is deterministic: no clock, no randomness, two runs
produce byte-identical output.

Bounty: https://make.fun/bounty/png-squeeze-01-run-20261127
