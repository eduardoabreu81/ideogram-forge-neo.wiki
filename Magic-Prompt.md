# Magic Prompt

Ideogram's models were trained on long, structured JSON captions. **✨ Magic Prompt** turns a short idea into one, on your own GPU: it runs Ideogram 4.6's official prompt-enhancer LoRA on the Qwen3-VL text encoder that is already loaded. No API key, no second model, nothing sent anywhere.

![The Ideogram accordion with its three buttons: Magic Prompt, Another version and Restore original](media/ui-magic-prompt.jpg)

## Contents

- [What it does](#what-it-does)
- [The three buttons](#the-three-buttons)
- [Edits](#edits)
- [With Regional Boxes](#with-regional-boxes)
- [What you need](#what-you-need)
- [Speed](#speed)

---

## What it does

![The same short prompts generated as they are and after Magic Prompt: a cat astronaut drinking coffee under a GOOD MORNING, SPACE sign, two versions, and a travel poster for the Grand Canyon and a bakery at night](media/magic-prompt.jpg)

*Ideogram 4.6, 12 steps, the same seed for each pair. Left: the short prompt as it is. Then the caption Magic Prompt wrote from it, and a second one from 🎲 Another version.*

![A short prompt for a woman at a flower market, as it is and after Magic Prompt: a plain greenhouse picture, then a styled street-market photograph](media/magic-prompt-portrait.jpg)

The short prompts:

```
a cat astronaut drinking coffee in a space station, with a sign that says GOOD MORNING, SPACE
a vintage travel poster for the Grand Canyon
a cozy bakery at night with a neon sign that says OPEN
a beautiful woman in a summer dress at a flower market
```

Magic Prompt reads your idea and the picture's **aspect ratio** (from Width and Height), writes a detailed brief, then turns the brief into a full caption: the scene, the style, the light, every object and every line of text as an element. The caption **replaces the prompt**, so you can read it and change anything before you generate.

<details>
<summary>The caption Magic Prompt wrote for the astronaut (82 seconds)</summary>

```json
{"high_level_description":"A soft 3D cartoon illustration of a tabby cat in a white astronaut suit floating mid-drink beside a small coffee station inside a curved-walled space station module, with a porthole showing Earth behind and a hand-lettered 'GOOD MORNING, SPACE' sign on the wall.","compositional_deconstruction":{"background":"Interior of a curved-walled space station module rendered in a soft 3D cartoon style with painterly cel-shading and rounded friendly forms. Warm pastel palette of cream, soft blue, and muted coral. The curved wall dominates the frame, with a large porthole window set into the upper portion showing Earth's blue curve and a scattering of distant stars. Soft-focus background modules line the rear wall with glowing indicator panels in muted coral and soft blue. A coiled cable trails along the wall surface. Gentle ambient cool blue light washes the upper portion of the scene from the porthole, with a warm cream glow from the lower-left coffee station on the opposite side.","elements":[{"type":"obj","desc":"Curved porthole window set into the upper background wall, large and rounded, the primary background element. Through it, Earth's blue curve is visible against the black of space, with a scattering of small white stars across the view. Cool blue light spills from the window into the module."},{"type":"obj","desc":"Compact coffee station on the lower-left of the frame, medium size. A chrome espresso machine with a small glass carafe, a stack of two white ceramic mugs, a tiny potted succulent in a small white pot on top, and a folded blue towel beside the base. Warm cream glow from the station washes the surrounding wall."},{"type":"obj","desc":"Tabby cat floating mid-drink, the focal subject, body filling roughly 40% of the frame height, positioned slightly right of center. Round orange tabby body with cream belly, white astronaut suit with silver reflective visor covering the face, white gloves, small red-and-white striped scarf tied around the neck. One paw raised to the rim of a small white mug. Eyes half-closed in contentment, gaze directed down at the mug. Cool blue ambient light washes the upper body, warm cream light on the lower body."},{"type":"obj","desc":"Small white ceramic coffee mug, anchored just below the cat's raised paw, small in size. A thin curl of steam rises from the rim with subtle motion blur. Cream color with a simple handle on the right side."},{"type":"obj","desc":"Small floating coffee bean resting near the cat's left shoulder, dark brown with a subtle motion blur. Rounded glossy form with a small indentation on the surface."},{"type":"obj","desc":"Hand-lettered sign hanging on the curved wall above the cat, slightly tilted. Soft coral rounded-rectangle plaque with a thin white border, cream lettering centered on the plaque."},{"type":"text","text":"GOOD MORNING, SPACE","desc":"Medium-sized hand-lettered text centered on the coral plaque above the cat. Chunky rounded sans-serif, cream color, slightly tilted to match the plaque's tilt, horizontal."}]}}
```

</details>

## The three buttons

They are in the **Ideogram** accordion of txt2img and img2img.

| Button | What it does |
| :--- | :--- |
| **✨ Magic Prompt** | Rewrites the prompt box as a caption. The **Seed** box drives it: the same seed writes the same caption, -1 picks a new one |
| **🎲 Another version** | Writes a new caption from your **original** prompt with a new seed - not from the caption already in the box |
| **↩ Restore original** | Puts your prompt back as it was before Magic Prompt |

Edit the prompt by hand after Magic Prompt, and that edited text becomes the new original the next time you click ✨.

## Edits

In **img2img** with an **Ideogram 4.6** checkpoint, Magic Prompt **looks at the picture** (and ImageStitch's pictures) and writes an **instruction caption** for the edit: what changes, what stays, and the style.

![A dune landscape at sunset and the edit from "make the sky stormy, with lightning" written up by Magic Prompt: the sky is dark and full of lightning, the dunes, lagoons and the walking figure are unchanged](media/magic-prompt-edit.jpg)

*The request was only "make the sky stormy, with lightning". Magic Prompt's instruction said what to change (the sky) and what to keep (the dunes, the lagoons, the walking figure).*

<details>
<summary>An instruction caption Magic Prompt writes</summary>

```json
{"instruction_caption":{"high_level_instruction":"Transform the sunset sky of the desert landscape in image 1 into a dramatic stormy sky filled with lightning.","content_change_instructions":[{"type":"background_variation","desc":"Replace the clear pink and orange sunset sky in the top third of image 1 with a dark, stormy sky filled with heavy charcoal and dark purple storm clouds, featuring bright jagged yellow and white lightning bolts illuminating the cloud cover."}],"content_that_stay_the_same":[{"type":"object_reference:object_same","desc":"The rolling white sand dunes, turquoise water pools, and the small solitary figure walking along the path in the bottom-center from image 1."}],"style_change_instructions":[{"type":"color_palette","desc":"Shift the lighting and color palette from warm pink, orange, and soft twilight tones to high-contrast, dramatic storm lighting with deep shadows and bright electric highlights from the lightning."}],"style_that_stay_the_same":[{"type":"style_reference","desc":"The wide panoramic landscape photography style and sharp detail from image 1."}]}}
```

</details>

Your request can be in any language Qwen understands; the instruction comes out in English.

## With Regional Boxes

Magic Prompt writes a new caption **without boxes**. So the order is:

1. Write your idea, click **✨ Magic Prompt**
2. In **Regional Boxes**, click **Read from prompt**: every element appears with a **Draw** button
3. Draw the boxes you care about (the others stay where the model puts them), add **+ LoRA** where you want one
4. **Write to prompt** and Generate

If you click ✨ again on a caption that has boxes, the boxes are gone: **↩ Restore original** brings that caption back.

## What you need

The Magic Prompt LoRA in `models/Lora`, one of:

- `qwen3vl_8b_ideogram_4.6_magic_prompt_lora_bf16.safetensors` (0.84 GB), in the `loras` folder of [ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) - accept the license on the page first
- `ideogram46_magic_prompt_bf16.safetensors`, from the public copy [AI-Joe-git/Ideogram-4.6-dev-ComfyUI-INT8](https://huggingface.co/AI-Joe-git/Ideogram-4.6-dev-ComfyUI-INT8) - no sign-in

Any `.safetensors` with "magic" and "prompt" in its name is found. Without it, the buttons show a message with these two links and the prompt stays as it was.

- Works with **Ideogram 4** loaded too (same text encoder, same caption format). Edit instructions need Ideogram 4.6
- **[Ideogram] Magic Prompt temperature** (0.7) and **maximum length** (2048 tokens) are in [Settings](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Settings#captions-loras-and-magic-prompt)
- Also available to scripts: [API](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/API#magic-prompt)

## Speed

| Task | On an A40 |
| :--- | :--- |
| Text-to-image caption (two steps, ~1000-1400 tokens) | 80-120 s |
| Edit instruction (one step, ~250 tokens) | ~25 s |

It writes about 12 tokens per second in bfloat16. On RTX 20 cards and older it runs in float32 and takes longer. The console shows each step's tokens and time.

### On cards with 12 GB or less

The Qwen3-VL text encoder (about 10 GB) doesn't fit on these cards, so Forge keeps part of it in system RAM and brings it over for every token: that copy is most of the time a caption takes. Since v0.2.3, while Magic Prompt writes:

- the text encoder's word table (1.2 GB, read one word at a time) and, in txt2img, its vision part (0.6 GB) wait in RAM, so their room on the GPU holds the parts that work on every word
- the Magic Prompt LoRA leaves the GPU when it finishes (before, it stayed there and took 0.84 GB from the next pass and from your generations)

Your next generation loads the text encoder as usual. Measured on an 8 GB card (Radeon RX 7600M XT), the same prompt and seed:

| | v0.2.2 | v0.2.3 |
| :--- | :---: | :---: |
| Text encoder kept in RAM while it writes | 4.2 GB | 1.2-1.5 GB |
| 64 tokens | 498 s | 249-366 s |

The console line `loaded partially; ... MB loaded, ... MB offloaded` just before `[Ideogram] Magic Prompt:` shows how much stays in RAM on your card. Forge's `--pin-shared-memory` launch argument may make that copy faster.
