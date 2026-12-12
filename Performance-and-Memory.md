# Performance and Memory

Times measured on one NVIDIA A40 (48 GB) on RunPod with Forge Neo 2.33.1, torch 2.14 and CUDA 13, the INT8 ConvRot files, the `qwen3vl_8b_fp8_scaled` text encoder, Euler, from a click on Generate to the saved picture with the model already loaded. Expect a newer card (RTX 4090, 5090) to be faster, and a smaller one to be slower where it has to offload.

## Time per picture

| Model and settings | Size | Steps | Time | Per step |
| :--- | :--- | :---: | :---: | :---: |
| **Ideogram 4.6**, CFG 1 | 1024x1024 | 12 | **12-14 s** | ~1.0 s |
| Ideogram 4.6 | 1536x1536 | 12 | 30 s | ~2.4 s |
| Ideogram 4.6 edit (one picture as reference) | 1216x832 | 12 | 16-17 s | ~1.3 s |
| **Ideogram 4**, CFG 7, unconditional model | 1024x1024 | 20 | **36-38 s** | ~1.7-1.9 s |
| Ideogram 4, Turbo | 1024x1024 | 12 | 24 s | |
| Ideogram 4, Quality | 1024x1024 | 48 | 88 s | |
| Ideogram 4, CFG 1 (no guidance) | 1024x1024 | 20 | 22 s | ~1 s |
| Ideogram 4 with ostris' TurboTime LoRA, CFG 1 | 1024x1024 | 8 | 9 s | |
| Ideogram 4 with TurboTime | 832x1216 | 4 | 5 s | |

Ideogram 4 with guidance runs two passes per step (the prompt's and the unconditional one), which is why it takes about twice the time per step of Ideogram 4.6.

## Magic Prompt

| Task | Tokens written | Time |
| :--- | :---: | :---: |
| Text-to-image caption (two steps: brief, then caption) | ~1100-1400 | 90-120 s |
| Edit instruction (one step, with the picture) | ~230 | ~25 s |

About 12 tokens per second in bfloat16 on the A40; on cards without bfloat16 (RTX 20 and older) it runs in float32 and is slower.

On a card where the text encoder doesn't fit, the part kept in RAM is brought over for every token and sets the speed. Since v0.2.3 Magic Prompt loads the text encoder without its word table and, in txt2img, without its vision part, and its LoRA leaves the GPU when it finishes: on an 8 GB card the part kept in RAM went from 4.2 GB to 1.2-1.5 GB and writing took about half the time ([Magic Prompt](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Magic-Prompt#on-cards-with-12-gb-or-less)).

## Memory

Forge keeps models in VRAM as long as they fit, so on a 48 GB card the peak is "everything loaded", not the minimum:

| Loaded | Peak VRAM (A40) |
| :--- | :--- |
| Ideogram 4 + its unconditional model + text encoder + autoencoder | 31.4 GB |
| Ideogram 4.6 + text encoder + autoencoder | 30.4 GB |

What the files take:

| File | Size |
| :--- | :--- |
| Ideogram 4 or 4.6, INT8 ConvRot | 9.6 GB |
| Ideogram 4 unconditional, INT8 ConvRot | 9.6 GB |
| ostris' unconditional LoRA (instead of the model above) | 0.1 GB |
| Ideogram 4, GGUF Q4_0 (and its unconditional model) | 5.6 GB each |
| Ideogram 4, NVFP4 (and its unconditional model) | 5.5 GB each |
| Text encoder, fp8 scaled / INT8 / NVFP4 | 10.6 / 9.4 / 6.3 GB |
| Autoencoder | 0.3 GB |

![The BLUE HARBOR poster and the street photo with the INT8 ConvRot files and with the GGUF Q4_0 files of Ideogram 4 and its unconditional model](media/formats.jpg)

*Ideogram 4, 20 steps, CFG 7 with the unconditional model in the same format. GGUF Q4_0 keeps the layout and the text at a little more than half the size; fine detail and colour suffer most in photographs.*

### Smaller Ideogram 4.6 files

![A street portrait, an edit of it, the BLUE HARBOR poster and a wristwatch with Ideogram 4.6 in INT8 ConvRot (9.6 GB), PotatoForge's mixed W5A8/W6A8 (7.0 GB) and its W4A8 (5.7 GB): the three look nearly the same](media/quants-46.jpg)

*Ideogram 4.6, the same seeds. [PotatoForge's quants](https://huggingface.co/PotatoForge/Ideogram-4.6-dev-Mixed-INT-Quants) keep the picture almost unchanged - text, faces and edits included - at 7.0 and 5.7 GB instead of 9.6 GB, and run as fast (12-15 s at 1024x1024 on the A40). They load as they are on an up-to-date Forge Neo.*

On a smaller card Forge moves models between system RAM and VRAM as needed (the text encoder is used only at the start; the autoencoder only at the end), so the diffusion model is the part that must fit, or be partly offloaded.

### Saving memory with Ideogram 4

- **ostris' unconditional LoRA** instead of the full unconditional model: 9.5 GB less, a close result ([Guidance and Schedules](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Guidance-and-Schedules#the-unconditional-model-or-ostris-lora))
- **CFG 1 with TurboTime**: one pass per step and 4-8 steps, no unconditional model at all ([LoRAs](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/LoRAs#turbotime-few-steps))
- **Smaller files**: GGUF Q4_0 or NVFP4 (RTX 50) for the main and the unconditional model; the NVFP4 text encoder

### Saving memory with Ideogram 4.6

- PotatoForge's **mixed** (7.0 GB) or **W4A8** (5.7 GB) file instead of INT8 ConvRot (9.6 GB), with no visible loss in our tests (above)
- **Never OOM** (Forge's built-in extension) works with Ideogram

## RTX 20 and older (no bfloat16)

These cards compute in float16. The extension keeps Ideogram's residual stream in float32 and scales the two branches that could overflow float16, so the picture is the bfloat16 one up to rounding - no black pictures, no NaNs. Tested by making Forge treat an A40 as a card without bfloat16: the street photo, the comic strip and the poster came out the same as in bfloat16 to the eye. Not yet tested on a real RTX 20 card; reports are welcome.
