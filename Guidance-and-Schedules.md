# Guidance and Schedules

How Ideogram 4 is sampled, and the choices you have. Ideogram 4.6 runs without guidance at 12 steps and needs none of this; its own schedule is at the end.

## Contents

- [Ideogram 4's guidance](#ideogram-4s-guidance)
- [The unconditional model, or ostris' LoRA](#the-unconditional-model-or-ostris-lora)
- [Polish steps](#polish-steps)
- [Schedules: Turbo, Default, Quality](#schedules-turbo-default-quality)
- [Ideogram 4.6's schedule](#ideogram-46s-schedule)
- [Other samplers and schedule types](#other-samplers-and-schedule-types)

---

## Ideogram 4's guidance

Most models run classifier-free guidance with the **negative prompt**: one prediction with your prompt, one with the negative prompt, and CFG pushes the picture away from the second. Ideogram 4 does not use a negative prompt. Its pipeline blends:

```
7 × (the model with your prompt) − 6 × (a second, unconditional model that sees the picture alone)
```

The second model was trained without text, so the guidance pushes the picture toward "what your prompt adds to a picture" - sharper typography, cleaner layouts, more of the prompt's detail.

![The BLUE HARBOR poster four ways: CFG 1 without guidance, CFG 7 with the negative prompt pass, CFG 7 with the unconditional model, CFG 7 with ostris' unconditional LoRA](media/guidance.jpg)

*Ideogram 4, the poster caption from [Writing Prompts and JSON Captions](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Writing-Prompts-and-JSON-Captions#json-captions), 20 steps, Ideogram 4 Default, seed 42.*

With **[Ideogram 4] Ideogram's guidance** on (the default), the extension runs Forge's negative pass as Ideogram's unconditional pass: on the picture alone, with the unconditional weights. Whatever you write as negative prompt is not used then.

## The unconditional model, or ostris' LoRA

| | File | Memory | Result |
| :--- | :--- | :--- | :--- |
| **The unconditional model** | `ideogram4_unconditional_int8_convrot.safetensors` in `models/Stable-diffusion` | a second 9.6 GB model | Ideogram's reference |
| **ostris' unconditional LoRA** | `ideogram_4_unconditional_lora_r16.safetensors` in `models/Lora` | 109 MB | close to the model |
| **Neither** | - | - | the negative prompt runs as for any model |

**[Ideogram 4] Unconditional weights** chooses: **Automatic** takes the full model when there is one, else the LoRA. The full model is loaded next to the main one and Forge's memory management offloads it like any other model. ostris' LoRA is applied to the main model during the unconditional pass only - do not put it in the prompt.

Your own LoRAs are added to the unconditional pass too, so they are not amplified by the guidance ([LoRAs and Ideogram 4's guidance](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/LoRAs#loras-and-ideogram-4s-guidance)).

## Polish steps

Ideogram's presets run the last steps at **guidance 3** instead of 7: one step in 16 (1 of 12, 2 of 20, 3 of 48). The extension does the same whenever CFG is above 3. Change the value or the number of steps in [Settings](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Settings#ideogram-4-guidance), or turn them off.

## Schedules: Turbo, Default, Quality

![The poster with Turbo at 12 steps, Default at 20, Quality at 48, and Default without the polish steps](media/schedules.jpg)

*Ideogram 4, CFG 7 with the unconditional model, seed 42; times on an A40.*

| Schedule type | Steps | CFG | |
| :--- | :---: | :---: | :--- |
| **Ideogram 4 Turbo** | 12 | 7 | fast drafts |
| **Ideogram 4 Default** | 20 | 7 | the everyday choice |
| **Ideogram 4 Quality** | 48 | 7 | the most detail; diffusers' default |

All three are Ideogram's logit-normal schedules, and they follow the picture's size: a larger picture gets more of its steps at high noise, so it keeps its composition without changing any setting (Hires. fix passes included). Set Steps to match the schedule; the sampler is **Euler**.

## Ideogram 4.6's schedule

**Ideogram 4.6**: 12 steps, CFG 1, Euler. Selecting a 4.6 checkpoint sets these for you ([Settings](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Settings#ideogram-46-editing-and-references)). CFG above 1 makes Ideogram 4.6 overcook: it was trained to run without guidance.

## Other samplers and schedule types

Every other Schedule type runs on Forge's flow schedule with a shift that follows the same size rule, and other samplers work. Ideogram's schedule types with Euler are what Ideogram uses and what this wiki's pictures used.
