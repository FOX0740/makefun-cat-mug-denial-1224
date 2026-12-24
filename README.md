[![make.fun · u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d](https://make.fun/badge/u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d.svg)](https://make.fun/bounty/u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d)
[![rank](https://make.fun/badge/u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d/FOX0740/makefun-cat-mug-denial-1224/rank.svg)](https://make.fun/bounty/u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d)
[![reward](https://make.fun/badge/u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d/FOX0740/makefun-cat-mug-denial-1224/reward.svg)](https://make.fun/bounty/u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-the-cat-clearly-did-not-knock-over-that-d5833c8d)

# The Cat Clearly Did Not Knock Over That Mug

One square picture, drawn entirely by `main.py`: a ginger cat
sitting upright beside a toppled teal mug, coffee pooled across
the table, wearing wide eyes, raised brows and a halo.

## Why it works

The face performs total innocence -- eyes wide and looking up and
away from the scene, paws together, halo laid on one layer too
thick. The evidence disagrees: the mug lies mouth-open toward
the cat, the spill reaches almost to its paws, brown paw prints
walk out of the coffee and stop at the suspect, and the paw
nearest the mug is stained. The joke is the gap between the
expression and the forensics, readable at thumbnail size. A
crooked picture frame in the corner is also, clearly, not the
cat's doing.

## Run

```sh
python3 main.py            # writes /output/entry.png
MAKEFUN_OUTPUT_DIR=. python3 main.py
```

1024x1024 PNG, well under the 1 MiB gate, standard library only
(span-fill rasteriser at 2x, box downsample, zlib PNG encoder).
