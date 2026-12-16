# Troubleshooting

## Contents

- [The extension says it is disabled](#the-extension-says-it-is-disabled)
- [The picture is noise, grey or grainy](#the-picture-is-noise-grey-or-grainy)
- ["Image blocked by safety filter"](#image-blocked-by-safety-filter)
- [Ideogram 4 pictures look burnt with a LoRA](#ideogram-4-pictures-look-burnt-with-a-lora)
- [Ideogram 4's colours are too strong without a LoRA](#ideogram-4s-colours-are-too-strong-without-a-lora)
- [Magic Prompt says the LoRA is missing](#magic-prompt-says-the-lora-is-missing)
- [Magic Prompt is slow](#magic-prompt-is-slow)
- [An edit changed the whole picture, or nothing](#an-edit-changed-the-whole-picture-or-nothing)
- [The edit came out at another size](#the-edit-came-out-at-another-size)
- [A word is misspelled in the picture](#a-word-is-misspelled-in-the-picture)
- [Steps and CFG changed by themselves](#steps-and-cfg-changed-by-themselves)
- [Out of memory](#out-of-memory)
- [Errors that are not from this extension](#errors-that-are-not-from-this-extension)

---

## The extension says it is disabled

The console line at start-up gives the reason:

- **An old Forge Neo**: update Forge Neo (the `neo` branch). Forge keeps working; only Ideogram is off
- **Another Ideogram extension installed**: two extensions cannot both own Ideogram. Disable or remove one of them and restart

## The picture is noise, grey or grainy

- Under **VAE / Text Encoder** select **both** the `qwen3vl_8b_...` text encoder and `flux2-vae`. With only one, Forge has nothing to decode with, or nothing to read the prompt with
- Use the stock `flux2-vae.safetensors`; the extension applies Ideogram's own latent statistics to it
- Use Ideogram's schedules (**Ideogram 4 Default / Turbo / Quality**, **Ideogram 4.6**). Other schedule types work, but at Ideogram's step counts they may leave grain
- Ideogram 4.6 at CFG above 1 overcooks: it runs without guidance

## "Image blocked by safety filter"

A grey picture with these words is what the model draws when the caption it receives is broken: it was trained with that picture standing in for blocked ones. The usual cause was a JSON caption cut at its first `#` colour by Forge's **prompt comments**, which treat `#` as the start of a comment. The extension now recovers the caption as you wrote it and says so in the console:

```
[Ideogram] JSON caption taken as written: its # colors had been cut as prompt comments
```

If you still see it, check that the JSON is valid (the console lists what the caption verifier finds wrong) and that you are on version 0.1.0 or later.

**Ideogram 4 also draws it for some ordinary prompts.** A plain chalkboard-menu prompt came out as this grey picture at three of four seeds with Ideogram 4 at CFG 7 - with the unconditional model, with ostris' LoRA and with the negative prompt alike - while the fourth seed and Ideogram 4.6 drew the menu. It comes from the model, not from the extension: guidance strengthens a pull toward the picture it was trained to show for blocked captions. It happens most with **portraits**: three of five ordinary prompts of a young woman came out this way with Ideogram 4 ([Ideogram 4 or 4.6](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Ideogram-4-or-4.6#portraits)). Try another seed, reword the prompt, or use Ideogram 4.6.

## Ideogram 4 pictures look burnt with a LoRA

Dark backgrounds, oversaturated colours, the scene replaced by the LoRA's training pictures: the LoRA acted in the main pass but not in the unconditional one, and Ideogram 4's guidance multiplied its effect about 7 times. Keep **[Ideogram 4] The prompt's LoRAs in the unconditional model too** on (the default). See [LoRAs and Ideogram 4's guidance](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/LoRAs#loras-and-ideogram-4s-guidance).

## Ideogram 4's colours are too strong without a LoRA

The negative prompt is running instead of the unconditional model. With the model in its folder, the console says `[Ideogram] unconditional model ... loaded` at the first generation. Before version 0.3.0 the extension did not find it when the folder was a link to another place: update the extension.

## Magic Prompt says the LoRA is missing

A warning stays on screen with where to download it: the official file from the `loras` folder of ideogram-ai/Ideogram-4.6-dev-Comfy (accept the license first), or `ideogram46_magic_prompt_bf16.safetensors` from the public copy AI-Joe-git/Ideogram-4.6-dev-ComfyUI-INT8. Put it in `models/Lora`. Any file with "magic" and "prompt" in its name is found.

## Magic Prompt is slow

A text-to-image caption is written in two steps, about 1300 tokens in all: 90-120 seconds on an A40. It runs on the text encoder in bfloat16 where the card has it; on RTX 20 cards and older it runs in float32 and takes longer. An edit instruction is one step, about 25 seconds. The console shows the speed:

```
[Ideogram] Magic Prompt: 817 tokens in 62.7s (bfloat16)
```

On a card with 12 GB or less, part of the text encoder stays in system RAM and comes over for every token, a few tokens per second at most. Update to v0.2.3 or newer (Extensions → Check for updates): it leaves more room on the GPU for the text encoder while Magic Prompt writes, about twice as fast on an 8 GB card. The line `loaded partially; ... MB offloaded` just before the Magic Prompt line shows how much stays in RAM ([Magic Prompt](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Magic-Prompt#on-cards-with-12-gb-or-less)).

## An edit changed the whole picture, or nothing

- **Denoising strength must be 1** for an edit. Below 1 it is not an Ideogram edit
- **Ideogram 4.6 only**: Ideogram 4 cannot edit; with it, img2img is plain image-to-image
- **[Ideogram 4.6] Enable Reference** must be on
- **Update the extension**: before version 0.3.0, an edit with the seed and size that had made its picture was ignored, whole or in part ([Any seed works](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Editing#any-seed-works))
- Write the change and what stays: "Change the sign to say OPEN LATE. Keep everything else the same."
- A restyle ("turn it into a watercolor") needs **Snapback off**, otherwise Snapback brings most of the original back

## The edit came out at another size

Edits are made at the picture's own size on the model's 32-pixel grid (a 1000x750 picture is edited at 992x736) and brought back to the picture's size, whatever Width and Height say. The infotext records `Ideogram edit size: 992x736 (picture 1000x750)`. Turn off **[Ideogram 4.6] Edit at the picture's own size** to use Width and Height instead.

## A word is misspelled in the picture

Both models write well but not perfectly, mostly in small text and unusual words. Try another seed, put the text in quotes, make it larger, or use a JSON caption with the text in its own `text` element ([Text Rendering](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Text-Rendering)). Prompt emphasis such as `(word:1.2)` is not applied to Ideogram.

## Steps and CFG changed by themselves

Selecting an Ideogram 4.6 checkpoint switches Steps, CFG and Schedule type to 12, 1 and Ideogram 4.6 when they still hold Ideogram 4's values, and back. Values you set yourself are kept, and the console says when it switched. Turn this off with **[Ideogram 4.6] Its own sampling settings**.

## Out of memory

See [Performance and Memory](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Performance-and-Memory): ostris' unconditional LoRA instead of the full unconditional model saves a whole model; GGUF and NVFP4 files are smaller; Forge's **Never OOM** works with Ideogram.

## Errors that are not from this extension

Lines that do not start with `[Ideogram]` usually come from another extension running on every generation. If an error names another extension (a video model's frame-count check, for example), disable that extension for Ideogram or report it there.
