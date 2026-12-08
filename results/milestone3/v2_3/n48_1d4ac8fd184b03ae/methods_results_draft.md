# Milestone 3 — Evaluation and Analysis

## Methods

We evaluated Stable Diffusion 1.5 and the previously trained UNet LoRA checkpoints using a fixed proportional stratified subset of 48 of the 260 held-out test pairs. The original split and dataset signatures were verified. Each configuration used the same captions and per-image random seeds. No samples were discarded based on visual quality. We extracted 2048-dimensional Inception features with torch-fidelity to estimate FID against the same real test subset; IS was calculated with 4 equal splits. An independent CLIP model (ViT-B/32) measured prompt-image alignment as 100 times nonnegative cosine similarity. Raw and postprocessed images were evaluated at a consistent 512x512 representation; 24x24 outputs were enlarged using nearest neighbor. The FID estimates are sample-size dependent, and ImageNet/CLIP features may be poorly matched to pixel art. IS measures classifier confidence and diversity, not aesthetic quality or prompt adherence. No statistical significance is claimed.

## Results

Real reference: | sample_count | FID | IS_mean | IS_std | CLIPScore_mean | CLIPScore_std |
| --- | --- | --- | --- | --- | --- |
| 48 | 0.0000 | 1.9852 | 0.0937 | 33.0939 | 2.8207 |

### Baseline vs. Improved Model

| label | sample_count | FID | IS_mean | IS_std | CLIPScore_mean | generation_seconds_per_image |
| --- | --- | --- | --- | --- | --- | --- |
| Base DDIM | 48 | 374.6945 | 4.1342 | 0.2782 | 31.8861 | 1.7287 |
| Base EulerA | 48 | 324.5930 | 3.5266 | 0.5584 | 33.0083 | 1.7366 |
| LoRA 1.0 DDIM | 48 | 136.6817 | 1.4239 | 0.0492 | 31.6971 | 1.9672 |
| LoRA 1.0 EulerA | 48 | 105.0363 | 1.9563 | 0.2604 | 33.1255 | 1.9664 |
| Optimized LoRA | 48 | 124.0403 | 1.9446 | 0.4245 | 33.4968 | 1.9674 |

### Checkpoint Evaluation

| label | sample_count | FID | IS_mean | IS_std | CLIPScore_mean | generation_seconds_per_image |
| --- | --- | --- | --- | --- | --- | --- |
| Step 500 | 48 | 129.0867 | 2.2197 | 0.6499 | 32.4181 | 1.9696 |
| Step 1000 | 48 | 119.5299 | 2.0649 | 0.2292 | 33.6119 | 1.9661 |
| Step 1500 | 48 | 126.8537 | 1.9193 | 0.3994 | 33.0088 | 1.9678 |
| Step 2000 | 48 | 122.5891 | 2.0540 | 0.4555 | 33.3677 | 1.9695 |
| Step 2500 | 48 | 124.0403 | 1.9446 | 0.4245 | 33.4968 | 1.9674 |

### LoRA Strength

| label | sample_count | FID | IS_mean | IS_std | CLIPScore_mean | generation_seconds_per_image |
| --- | --- | --- | --- | --- | --- | --- |
| 0.40 | 48 | 163.5203 | 2.7613 | 0.3827 | 34.0601 | 1.9689 |
| 0.55 | 48 | 120.0376 | 2.3462 | 0.2023 | 33.5147 | 1.9667 |
| 0.70 | 48 | 123.8984 | 2.1282 | 0.3945 | 33.3423 | 1.9687 |
| 0.75 | 48 | 124.0403 | 1.9446 | 0.4245 | 33.4968 | 1.9674 |
| 0.80 | 48 | 117.0780 | 1.9812 | 0.4348 | 33.7486 | 1.9670 |
| 1.00 | 48 | 105.0363 | 1.9563 | 0.2604 | 33.1255 | 1.9664 |

### Guidance Scale

| label | sample_count | FID | IS_mean | IS_std | CLIPScore_mean | generation_seconds_per_image |
| --- | --- | --- | --- | --- | --- | --- |
| 3 | 48 | 118.8232 | 1.8574 | 0.2920 | 33.5558 | 1.9659 |
| 5 | 48 | 122.8157 | 1.7877 | 0.2350 | 33.4531 | 1.9669 |
| 7.5 | 48 | 124.0403 | 1.9446 | 0.4245 | 33.4968 | 1.9674 |
| 9 | 48 | 121.3404 | 2.0382 | 0.5429 | 33.5384 | 1.9692 |

### Sampling Steps

| label | sample_count | FID | IS_mean | IS_std | CLIPScore_mean | generation_seconds_per_image |
| --- | --- | --- | --- | --- | --- | --- |
| 20 | 48 | 116.5336 | 2.1500 | 0.3419 | 33.5689 | 1.3532 |
| 30 | 48 | 124.0403 | 1.9446 | 0.4245 | 33.4968 | 1.9674 |
| 60 | 48 | 129.2520 | 1.7694 | 0.3633 | 33.1589 | 3.8066 |

### Text Embedding Choice

| label | sample_count | FID | IS_mean | IS_std | CLIPScore_mean | generation_seconds_per_image |
| --- | --- | --- | --- | --- | --- | --- |
| Final CLIP layer | 48 | 124.0403 | 1.9446 | 0.4245 | 33.4968 | 1.9674 |
| Penultimate CLIP layer | 48 | 120.3104 | 2.3327 | 0.5784 | 31.8743 | 1.9680 |

### 24x24 Postprocessing

| label | sample_count | FID | IS_mean | IS_std | CLIPScore_mean | generation_seconds_per_image |
| --- | --- | --- | --- | --- | --- | --- |
| Raw | 48 | 124.0403 | 1.9446 | 0.4245 | 33.4968 | 1.9674 |
| Nearest | 48 | 127.1872 | 2.0059 | 0.3726 | 33.8871 | N/A |
| Box | 48 | 156.9327 | 2.4376 | 0.4892 | 33.8807 | N/A |
| Box 16 colors | 48 | 126.6123 | 2.1387 | 0.3085 | 33.9114 | N/A |
| Box 8 colors | 48 | 113.6496 | 1.9823 | 0.2600 | 33.7927 | N/A |
| Box 5 colors | 48 | 112.7332 | 1.8933 | 0.1305 | 33.6454 | N/A |

## Interpretation to Complete

Compare the metric trends against the earlier human visual review. Explain any disagreements rather than treating a lower FID or higher IS as proof of aesthetic improvement. Inspect the fixed visual grids and high/low CLIPScore candidates, then complete human_review.csv with actual prompt-alignment judgments, successful and unsuccessful cases, and observed failure modes. Do not label metric-ranked candidates as confirmed successes or failures without inspection. Discuss the small evaluation sample, single seed per prompt, classifier domain mismatch, and the limited scope of the tested configurations.