# Notes on protocol.json

Two values in `protocol.json` look like errors when read on their own. They are not; this file explains both. Nothing in `protocol.json` was edited, and the round-3 metrics do not change.

## `available_test_count: 196` and `unavailable_test_count: 64`

The evaluation notebook read `data/metadata_3837_unique.jsonl` (3,837 records) as its metadata source, not `data/metadata.jsonl` (5,219 records) which was used for training. A held-out image is only usable as a prompt if it has a caption entry, so 64 of the 260 held-out test pairs had none in the deduplicated file (their captions were removed as repeats) and were reported as unavailable.

All 260 test images are present in `data/merged_images.zip`; no image file is missing. The 48 evaluated pairs are present in both metadata files and their captions are identical in both.

## `dataset_signature_matches: false`

The signature is `sha256(json.dumps({size, image_count, metadata_sha256}, sort_keys=True, ensure_ascii=False))`, see `digest()` in `notebooks/IE7615_P2_M3_V2_3.ipynb`.

| metadata file used | records | recomputed signature |
|---|---|---|
| `data/metadata.jsonl` | 5,219 | `11ca81af25ca33e508d65b79e508f01f3decd3abf6496a789e4056e0581c9daa` = the training signature |
| `data/metadata_3837_unique.jsonl` | 3,837 | `fe4b28520797be01e1a3e48d6e920eec4a7c0c75d30ed1c59d2cb1ab6b7a7fcc` = the value stored, so the flag is false |

Both use `data/merged_images_512.zip` (4,471,698 bytes). The flag differs only because the metadata record count differs; the archive size and the metadata hash both reproduce the training values.

The signature covers the ZIP size, not a hash of the ZIP bytes, so on its own it does not certify that the images are byte-identical to the training copy. The split file hash (`data_split.json` against `split_signature` in `run_config.json`) is checked by the notebook, which raises if it does not match.
