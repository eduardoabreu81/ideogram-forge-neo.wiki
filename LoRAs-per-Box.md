# LoRAs per Box

Write a `<lora:...>` tag inside one element of a JSON caption, and that LoRA acts **only inside the element's box** (and on the element's own words). Everything else in the picture is made without it. It works on Forge Neo and on [reForge](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/reForge#loras-per-box).

![The cat and dog four times: no LoRA, the yarn-art LoRA in the cat's box only, in the dog's box only, and on the whole picture](media/regional-lora.jpg)

*Ideogram 4, 20 steps, CFG 7 with the unconditional model, seed 11. The yellow and blue boxes are the elements' boxes; the LoRA is the [yarn-art LoRA](https://huggingface.co/linoyts/ideogram4-yarn-art-bf16) at strength 1.*

<details>
<summary>The caption with the LoRA in the cat's box</summary>

```json
{"high_level_description":"A cat and a dog sitting side by side on a wooden porch, a cozy afternoon scene.","compositional_deconstruction":{"background":"A sunlit wooden porch with a white railing and a green garden behind, soft afternoon light.","elements":[{"type":"obj","bbox":[150,40,950,480],"desc":"<lora:ideogram4_yarn_art:1> yarn art style, An orange tabby cat sitting upright, looking at the viewer."},{"type":"obj","bbox":[150,520,950,960],"desc":"A golden retriever sitting upright, tongue out, looking at the viewer."}]}}
```

For the whole picture, the tag goes after the caption instead: `{...} <lora:ideogram4_yarn_art:1>`.

</details>

## How to use it

1. Write (or draw) a JSON caption with boxes ([Layout with Boxes](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Layout-with-Boxes))
2. Put the LoRA tag and its trigger words in the `desc` of the element it is for
3. Generate. The infotext records `Ideogram regional LoRA: "ideogram4_yarn_art: box 1"`

In [Regional Boxes](https://github.com/eduardoabreu81/sd-regional-boxes-neo), the **+ LoRA** button next to a box puts the tag in the right place for you.

## What to expect

- **The whole box takes the LoRA**, the background inside it included. A box drawn tight around the subject keeps the LoRA off the background; a large box changes more of it
- **Several LoRAs, several boxes**: each tag acts in its own element's box. The same LoRA in two elements acts in both boxes
- **Strength** works as usual: `<lora:name:0.7>`
- **Under Ideogram 4's guidance** the LoRA is kept to its box in the unconditional pass too, so the box does not burn ([LoRAs and Ideogram 4's guidance](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/LoRAs#loras-and-ideogram-4s-guidance))

## Rules

- An element with a LoRA tag and **no `bbox`** keeps the LoRA global (the console says so)
- A LoRA tagged **both inside and outside** the elements stays global
- Only **plain LoRAs** (`lora_A` / `lora_B` or `lora_down` / `lora_up`) can be kept in a box; LoCon, DoRA and similar stay global, as do the layers that see no picture tokens (the time modulation). The console says which
- With Ideogram 4.6's reference pictures, the references never take a regional LoRA; only the new picture does
- Turn it off with **[Ideogram] Regional LoRA**: then every tag acts on the whole picture
- ADetailer's passes skip it (their crops no longer match the boxes)
