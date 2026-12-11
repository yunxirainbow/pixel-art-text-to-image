# Live Demo Results

Prompts given by the audience during our presentation on December 10, 2026. All runs used the step 2,500 LoRA weights, LoRA strength 0.75, Euler Ancestral, guidance scale 7.5 and seed 50.

| Prompt | Steps | Result | Files |
|---|---|---|---|
| pixel art of a red mushroom | 30 | works, red cap with white spots and a clear outline | `red_mushroom_30steps_*.png` |
| pixel art of a orange and apple | 30 | only one fruit, the apple is missing | `orange_and_apple_30steps_*.png` |
| pixel art of a orange and apple | 45 | still one fruit, more steps did not help | `orange_and_apple_45steps_*.png` |
| pixel art of a purple butterfly in a yelllow flower | 45 | butterfly is there, the flower is missing | `purple_butterfly_in_a_yelllow_flower_45steps_*.png` |
| pixel art of a purple butterfly | 45 | works, clean butterfly | `purple_butterfly_45steps_*.png` |

Single objects work well. Prompts with two objects often lose one of them, because each training caption describes one object. The prompt "yelllow" is spelled as it was typed during the demo.
