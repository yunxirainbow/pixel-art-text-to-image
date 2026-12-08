# Milestone 2 — Initial Training Observations

Dataset: 5219 pairs (train 4698, validation 261, test 260), 512x512 Integer Nearest + Padding.

Model: SD 1.5, frozen CLIP/VAE, UNet LoRA rank 16, alpha 16. Batch 12, accumulation 2, BF16, AdamW, LR 0.0001, cosine schedule, warmup 100, 2500 steps.

Best step: 2500, fixed validation noise MSE 0.012300. Checkpoint interval: 250.

Conditional generation: five prompt/reference/baseline/LoRA comparisons. CFG 3/5/7.5/10, DDIM/Euler schedulers, sampling steps 20/30/50, seed 42.

Qualitative findings: [Complete after inspecting images: object accuracy, pixel blocks, background, color counts, and diversity.]
