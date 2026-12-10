# Gallery

Results from our live demo notebook (`notebooks/IE7615_P2_Demo.ipynb`) on 20 prompts that were never used in our experiments.

Settings: best LoRA checkpoint (step 2,500), LoRA strength 0.75, Euler Ancestral sampler, guidance scale 7.5, 30 steps. Each run starts at seed 42 and adds 1 for each following prompt. The base model images use the same prompt and seed with LoRA turned off.

| File | What it shows |
|---|---|
| `gallery_overview.png` | All 20 prompts, base model next to our model |
| `fig_base_vs_ours.png` | 8 prompts that work well, for the report |
| `fig_limits.png` | Prompts outside our categories and failure cases |
| `fig_512_vs_24.png` | Our 512 by 512 output next to the final 24 by 24 sprite |
| `prompts/` | Single images for every prompt: base model, ours at 512, ours at 24 by 24 |

| Prompt | Category | Result | Note |
|---|---|---|---|
| bird | animals | works | clean outline, few colors |
| snail | animals | works | shell and antennae are clear |
| donut | food and drink | works | clean round shape |
| grapes | food and drink | works | clean shapes, simple colors |
| flower | plants and fungi | works | symmetric daisy, very clean |
| rabbit | animals | works | clear side view |
| cat | animals | works | clear face, few colors |
| strawberry | food and drink | works | clear shape and color |
| mushroom | plants and fungi | partly | shape is clear, background is noisy |
| dog | animals | partly | looks more like a fox |
| dinosaur | animals | partly | only the head and half the body |
| volcano | nature and landscapes | partly | a blue mountain with no lava |
| car | not in training data | works | clean car shape |
| house | not in training data | works | roof, walls and grass are clear |
| sword | not in training data | partly | blade is there, background is busy |
| robot | not in training data | breaks | unclear figure |
| snake | animals | breaks | messy shapes, the base model drew a better snake |
| fish | animals | breaks | turned into a blue blob |
| leaf | plants and fungi | breaks | too many scattered blocks |
| watermelon | food and drink | partly | pixel style is right, colors are wrong |

Twelve prompts come from the demo grid images, so their 512 by 512 files are 192 by 192 thumbnails. The eight prompts dog, fish, bird, snail, watermelon, donut, grapes and leaf are full resolution.
