# Pixel Art Text-to-Image Generation

IE 7615 Deep Learning for AI, Generative Project, Fall 2026
Study Group 6: Bingyan Zhu, Muhan Li, Ruoxi Chen

Final report: [docs/IE7615_P2_Final_Report.pdf](docs/IE7615_P2_Final_Report.pdf). Presentation slides: [docs/IE7615_P2_Final_Presentation.pdf](docs/IE7615_P2_Final_Presentation.pdf).

## Goal

General text-to-image models are good at photos and paintings, but they often fail at real pixel art. Their outputs have uneven pixel grids, blurry edges and too many colors. In this project we fine-tune Stable Diffusion 1.5 with LoRA on a pixel art dataset, so that a short text prompt becomes a clean pixel art sprite.

## Approach

1. Text encoder. The CLIP text encoder of Stable Diffusion 1.5 turns each caption into text embeddings.
2. Image generator. The UNet removes noise step by step in the VAE latent space, guided by the text embeddings.
3. Fine-tuning. We train LoRA weights of rank 16 on the UNet attention layers. The base model stays frozen, so only about 3.19 million parameters are trained.
4. Inference tuning. We compare samplers, LoRA strength, guidance scale, sampling steps, seeds, text embedding layers and 24 by 24 postprocessing.
5. Evaluation. We compare the base model and the fine-tuned model with FID, Inception Score, CLIP Score and human review.

## Main results

All numbers below use 48 held-out test prompts, the Euler Ancestral sampler, guidance scale 7.5 and 30 steps.

| Model | FID, lower is better | Inception Score | CLIP Score |
|---|---|---|---|
| Real pixel art | 0.00 | 1.985 | 33.09 |
| Base Stable Diffusion 1.5 | 324.59 | 3.527 | 33.01 |
| LoRA, strength 1.0 | 105.04 | 1.956 | 33.13 |
| LoRA, strength 0.75 | 124.04 | 1.945 | 33.50 |

![Base model and our model on unseen prompts](results/gallery/fig_base_vs_ours.png)

LoRA fine-tuning lowers FID by about 68 percent. Inception Score goes down, but real pixel art also has a low Inception Score, so this metric does not fit our task well. The full analysis is in `docs/IE7615_P2_Milestone3_Report.pdf`.

Final settings we recommend for generation.

| Setting | Value |
|---|---|
| LoRA weights | `best`, step 2,500 |
| LoRA strength | 0.75, with 0.7 to 1.0 as the useful range |
| Sampler | Euler Ancestral |
| Guidance scale | 7.5 |
| Sampling steps | 30 |
| Text embedding | final CLIP layer |
| Negative prompt | none |
| 24 by 24 postprocessing | Nearest, or Box with a 5-color cap (plain Box mixes in-between colors) |

## Dataset

We use a subset of the PixelGPT 24x24 dataset by unstonio.

- Source: https://huggingface.co/datasets/unstonio/pixelgpt-24x24-20k
- License: CC BY 4.0. The images and captions belong to the original authors.
- Changes we made: we kept four categories, which are animals, plants and fungi, food and drink, and nature and landscapes. This gives 5,219 image and caption pairs. We enlarged every 24 by 24 image to 512 by 512 with integer nearest neighbor scaling and padding, so the pixel edges stay sharp. We also added "pixel art of" to the start of every caption.
- The LoRA model was trained on all 5,219 pairs with a 90, 5 and 5 percent split. `data/metadata_3837_unique.jsonl` is a version with repeated captions removed, which we did not use for training.

The processed data is in `data/`.

## Repository layout

```
data/        Processed images and caption files
notebooks/   Colab notebooks, listed below in the order we ran them
results/     Training log, LoRA weights, comparison grids, metric tables and plots
docs/        Milestone reports and notes
```

| Notebook | What it does |
|---|---|
| `01_baseline_test.ipynb` | First test of base Stable Diffusion on 5 pixel art prompts |
| `IE7615_P2_M1_V3_2.ipynb` | Milestone 1. Data loading, CLIP text encoding and baseline images next to real samples |
| `IE7615_P2_M2_V1.ipynb` | Milestone 2. LoRA training, training log and first samples |
| `IE7615_P2_M2_V2_1.ipynb` | Round 1 of inference tests, a wide search over all settings |
| `IE7615_P2_M2_V2_2.ipynb` | Round 2 of inference tests, a finer search with Euler Ancestral |
| `IE7615_P2_M3_V2_3.ipynb` | Milestone 3. FID, Inception Score, CLIP Score and parameter studies on 48 test prompts |
| `IE7615_P2_M2_V3_UI.ipynb` | First version of the interactive generator |
| `IE7615_P2_Demo.ipynb` | Final demo. Interactive generator with a side by side view of the base model and our LoRA model |

Main result folders.

- `results/milestone2/sd15_pixelart_lora_rank16_bs12/` has the training config, `training_log.csv`, `training_loss.png`, sample images and the final LoRA weights in `best/`.
- `results/milestone2_test_v2_1/` and `results/milestone2_test_v2_2/` have the comparison grids from the two rounds of inference tests.
- `results/milestone3/v2_3/n48_1d4ac8fd184b03ae/` has the metric tables, plots and visual comparisons from Milestone 3.
- `results/gallery/` has our demo results on 20 unseen prompts, including prompts outside our training categories and failure cases. See its README for notes on every prompt. `results/gallery/live_demo/` has the prompts the audience gave us during the live demo.
- `results/human_review/` records where our visual judgements were made and what was written down. `gallery_review.csv` is the verdict for each of the 20 gallery prompts.

## How to run the demo

1. Open `notebooks/IE7615_P2_Demo.ipynb` in Google Colab and choose a GPU runtime.
2. Put the `results/milestone2/sd15_pixelart_lora_rank16_bs12/` folder in your Google Drive, and change `PROJECT_DIR` in Task 3 to the project folder that contains `results/`.
3. Run all cells. The first run downloads Stable Diffusion 1.5, which takes a few minutes.
4. Use either interface. Task 10 prints a public Gradio link that opens the demo as a web page in a new tab. Task 7 shows a simpler interface inside the notebook.
5. Type one prompt per line, for example "pixel art of a cat", and click Generate. In the web page, "pixel art of" is added for you if you leave it out.

Each prompt gives three images with the same seed. The first comes from the base model with LoRA turned off, the second is our 512 by 512 output, and the third is the final 24 by 24 sprite. Every prompt uses the seed set in the interface, so the same prompt and settings always give the same image, no matter which line it is on.

The other notebooks also expect the project folder in Google Drive. Training was run on an A100 GPU and took about 35 minutes. The evaluation ran on an L4 GPU.

## Human review and released weights

Our setting choices rest on looking at images. The records are the 30 comparison grids and 155 images in `results/milestone2_test_v2_1/`, the 35 grids and 300 images in `results/milestone2_test_v2_2/`, and the per-prompt verdicts in `results/gallery/README.md` (also as `results/human_review/gallery_review.csv`). We did not keep a numeric score sheet for the 48 test prompts, and no independent raters were involved. See `results/human_review/README.md`.

We release the final LoRA weights only (`results/milestone2/sd15_pixelart_lora_rank16_bs12/best/`, step 2,500). The checkpoint comparison used the intermediate saves from the same run; re-running training for 2,500 steps, about 35 minutes on one A100, regenerates them.

## Limitations

- Objects with complex shapes, such as honey bees and jellyfish, are still hard to draw.
- The model only learned four categories, so prompts outside them work less well.
- The training data still has repeated captions.
- The metrics were computed on 48 test prompts, and the human review was done by our own group.
- The model draws at 512 by 512 and we shrink the result to 24 by 24, so it does not draw on a real pixel grid.

## Progress

- [x] Milestone 1. Project setup, dataset choice and baseline prompt tests
- [x] Milestone 2. Text encoder and diffusion model integration, first fine-tuned results
- [x] Milestone 3. Evaluation with FID, Inception Score, CLIP Score and parameter studies
- [x] Milestone 4. Final report, results gallery and presentation
