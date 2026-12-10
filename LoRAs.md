# LoRAs

LoRAs work with Ideogram as with any model in Forge: put them in `models/Lora` and write `<lora:name:strength>` in the prompt, or pick them from the **Lora** tab. This page covers what is particular to Ideogram.

## Contents

- [LoRAs and Ideogram 4's guidance](#loras-and-ideogram-4s-guidance)
- [TurboTime: few steps](#turbotime-few-steps)
- [Ideogram 4 LoRAs on Ideogram 4.6](#ideogram-4-loras-on-ideogram-46)
- [In a JSON caption](#in-a-json-caption)
- [Which LoRAs load](#which-loras-load)

---

## LoRAs and Ideogram 4's guidance

Ideogram 4's guidance blends two predictions per step: `7 × (the model with your prompt) − 6 × (the unconditional model)`. The unconditional model is a second model, and Forge applies your LoRAs to the main model only. With the LoRA in one prediction and not the other, the guidance **multiplies the LoRA's effect about 7 times**: the scene is replaced by the LoRA's training pictures, the background goes dark, the colours burn.

This extension adds the prompt's LoRAs to the unconditional model too (a LoRA kept in a box stays in its box there as well), so both predictions carry the LoRA and only your prompt is amplified:

![A cat and a dog on a porch with a yarn-art LoRA: on top with the LoRA in the main pass only, as diffusers runs it, the porch turns black and the colours burn; below with the LoRA in both passes, the porch, railing and garden stay and the animals are knitted](media/lora-guidance.jpg)

*Ideogram 4, 20 steps, CFG 7 with the unconditional model, seed 11, the yarn-art LoRA at strength 1. Left: the LoRA in the main pass only (how diffusers' pipeline loads LoRAs). Right: in both passes (this extension). Bottom row: the LoRA kept in the cat's box ([LoRAs per Box](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/LoRAs-per-Box)).*

- On by default: **[Ideogram 4] The prompt's LoRAs in the unconditional model too**. Turn it off to get diffusers' behaviour
- Not needed with **ostris' unconditional LoRA** or with the **negative prompt** pass: both run the main model, which already has your LoRAs
- Not needed at **CFG 1** (no guidance), nor with **Ideogram 4.6** (no guidance)
- If a LoRA still looks too strong under guidance, lower its strength: guidance makes every difference stronger

## TurboTime: few steps

[ostris' TurboTime LoRA](https://huggingface.co/ostris/ideogram_4_turbotime_lora) turns Ideogram 4 into a few-step model that needs no guidance: **CFG 1, 4 to 8 steps**, no unconditional model.

![A street photo of a woman selling mangoes at 20 steps with guidance, and with TurboTime at 8 and 4 steps, and a wristwatch at 8 steps](media/turbotime.jpg)

*Ideogram 4, seed 7. TurboTime at strength 1, CFG 1, Euler, Ideogram 4 Default schedule.*

```
<lora:ideogram_4_turbotime_v1:1>
```

- Set **CFG 1** and **Steps 8** (4 for speed). At CFG 1 the unconditional pass does not run, so the unconditional model is not even loaded
- **8 steps** is close to the 20-step picture at a third of the time. **4 steps** is very fast but may duplicate people or objects: in the picture above a second face appears
- Combine it with style LoRAs as usual

## Ideogram 4 LoRAs on Ideogram 4.6

Ideogram 4.6 dev has the same architecture as Ideogram 4, so Ideogram 4 LoRAs load on it, but it was trained further and they have **much less effect**:

![The cat and dog with no LoRA on Ideogram 4.6, with the yarn-art LoRA on Ideogram 4.6 where the cat only gets a light yarn texture, and the same LoRA on Ideogram 4 where both animals are fully knitted](media/lora-on-46.jpg)

*The same caption and seed. On Ideogram 4.6 (12 steps, CFG 1) the yarn-art LoRA only adds a texture; on Ideogram 4 it changes the whole look.*

Use LoRAs trained on Ideogram 4.6 for 4.6 when they appear; Ideogram 4 LoRAs are for Ideogram 4.

## In a JSON caption

- A `<lora:...>` tag **after the caption**, or in its description or background, acts on the whole picture
- A tag **inside one element's `desc`** acts only in that element's box: [LoRAs per Box](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/LoRAs-per-Box)
- Put the LoRA's **trigger words** where they apply: in the element's `desc` for a regional LoRA, in the description for a global one

## Which LoRAs load

- Plain LoRAs (`lora_A` / `lora_B`, or `lora_down` / `lora_up`) in the ComfyUI layout (`diffusion_model.layers...`) or the diffusers layout (`transformer.layers...`, separate `to_q`, `to_k`, `to_v`)
- LoRAs trained on Ideogram 4 with ostris' AI Toolkit or diffusers' trainer load as they are
- **ostris' unconditional LoRA** is not a style LoRA: do not put it in the prompt. It goes in [Settings](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Settings#ideogram-4-guidance) as the unconditional weights
- **Magic Prompt's LoRA** is for the text encoder and is used by the ✨ button only: do not put it in the prompt either
