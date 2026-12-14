# Human review records

Our parameter choices rest on looking at images, so this folder records where those judgements were made and what was written down.

## What is recorded

| What was judged | Images | Where the record is |
|---|---|---|
| Gallery, 20 unseen prompts | 20 prompts, base model next to ours | `gallery_review.csv` (transcribed from `results/gallery/README.md`), images in `results/gallery/prompts/` |
| Round 1, wide search | 30 comparisons, 155 images | `results/milestone2_test_v2_1/all_comparisons.csv` and `grids/` |
| Round 2, fine search | 35 grids, 300 images | `results/milestone2_test_v2_2/all_comparisons.csv` and `grids/` |
| Live demo prompts, from the audience | 4 prompts, 30 and 45 steps | `results/gallery/live_demo/` |

## Where the full record is

`docs/IE7615_P2_Milestone3_Report.pdf` is the Milestone 3 report, 37 pages. It contains the round-by-round visual review, the tables that combine human observation with the metrics, and the side-by-side image grids for every setting. That document is the primary record; this folder only points at it and gives the machine-readable verdicts for the gallery.

## What is not recorded

We did **not** keep a numeric score sheet for the 48 test prompts. The two files below are the blank formats we rated on. They are kept so the format is visible, and they are empty:

- `results/milestone2_test_v2_1/human_rating_template.txt` (rounds 1 and 2)
- `results/milestone3/v2_3/n48_1d4ac8fd184b03ae/human_review.csv` (10 candidate images: 3 low CLIP Score, 3 high CLIP Score, 4 fixed)

The judgements themselves survive as the grids, the comparisons and the gallery verdicts, which is what the report cites. No independent raters were involved, and no inter-rater agreement is claimed.

## Why this matters for the report

The report says the three metrics do not fully measure pixel art quality and that human review is still needed. That claim is supported by the gallery verdicts, which are reproducible from the images, not by a score sheet. Read `gallery_review.csv` together with `results/gallery/README.md`.
