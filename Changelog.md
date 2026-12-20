# Changelog

See also the [releases](https://github.com/eduardoabreu81/ideogram-forge-neo/releases).

## v0.3.1 - Off reForge's Verified List

- **Off reForge's list of verified scripts** - the extension no longer adds itself to it, so reForge decides which scripts it has verified. reForge's notice about scripts not verified with a model family may name this extension again

## v0.3.0 - reForge, And Edits With Any Seed

- **Runs on reForge** - on [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge) (Panchovix, Gradio 6) the extension adds what its own Ideogram lacks. For Ideogram 4: Ideogram's guidance, schedules, latent statistics and Magic Prompt. For Ideogram 4 and 4.6: JSON captions with `#` colours, which reForge cuts as prompt comments, and LoRAs per box
- **Edits no longer ignored** - with Ideogram 4.6, editing a picture with the seed and size that made it changed little or nothing. Any seed works now, on both. Edits with the same seed and settings as before come out different; text-to-image pictures stay the same
- **Finds models in linked folders** - Ideogram 4's unconditional model and the Magic Prompt LoRA were missed when their folder was a link to another place, so the negative prompt ran instead and colours came out too strong
- **Schedules follow the picture's size again** - since Forge Neo's update of December 13, 2026, the Ideogram schedules ran as for 1024x1024 at every size

## v0.2.3 - Faster Magic Prompt On Smaller Cards

- **Magic Prompt gives the GPU memory back** - its LoRA (0.84 GB) stayed on the GPU after the first use, so the text encoder's next pass and your generations had that much less room; it now leaves when Magic Prompt finishes ([#1](https://github.com/eduardoabreu81/ideogram-forge-neo/issues/1), thanks to [@Saucermote](https://github.com/Saucermote))
- **Magic Prompt about twice as fast when the text encoder doesn't fit on the GPU** - while it writes, the text encoder's word table (1.2 GB, read one word at a time) and, in txt2img, its vision part (0.6 GB) wait in RAM, so their room on the GPU holds the parts that work on every word; on an 8 GB card, the part brought over from RAM for every word went from 4.2 GB to 1.2 GB and writing took half the time. Your next generation loads the text encoder as usual

## v0.2.2 - The Right Magic Prompt LoRA

- **Magic Prompt uses Ideogram's LoRA, whatever else is in your folders** - since v0.2.1 it looks in more folders, and it could take another file with "magic" and "prompt" in its name, which made it write nonsense instead of a caption; it now checks a file's layers before using it, prefers Ideogram's file names, skips the others with a line in the console and prints the full path of the one it loads ([#1](https://github.com/eduardoabreu81/ideogram-forge-neo/issues/1), thanks to [@Saucermote](https://github.com/Saucermote))
- **A warning when the text encoder isn't Ideogram's** - Magic Prompt says so in the console when the selected text encoder has few of the LoRA's layers

## v0.2.1 - Models in Other Folders

- **Magic Prompt finds its LoRA in the folders Forge Neo borrows** - with `--forge-ref-a1111-home`, `--forge-ref-comfy-home`, `extra_model_paths.yaml`, `--lora-dirs` or `--text-encoder-dirs`, the Magic Prompt LoRA is found in those folders too, not only in Forge Neo's own `models/Lora`; the same goes for the unconditional model or LoRA of Ideogram's guidance ([#1](https://github.com/eduardoabreu81/ideogram-forge-neo/issues/1), thanks to [@Saucermote](https://github.com/Saucermote))

## v0.2.0 - Forge Neo's New Presets

- **Works with Forge Neo's new UI presets** - after Forge Neo's [presets update](https://github.com/Haoming02/sd-webui-forge-classic/pull/1680) the extension stayed disabled; it now loads on the new Forge Neo and on older ones. The preset is now called **Ideogram** and shows in Forge's **Preset Editor** (Settings > System), where you can change it; choosing an Ideogram 4.6 checkpoint still switches it to 4.6's settings
- **Suggestions for Model Profiles** - with [Model Profiles](https://github.com/eduardoabreu81/sd-model-profiles-neo) installed, the four sampling settings are suggested: **Ideogram 4** default (20 steps), fast (12) and best (48), all at CFG 7, and **Ideogram 4.6** (12 steps, CFG 1)

## v0.1.1 - Magic Prompt In img2img

- **Magic Prompt works in img2img** - the ✨ Magic Prompt and 🎲 Another version buttons stopped with `'str' object has no attribute 'convert'` in the img2img tab; they now read the img2img picture and write the edit instruction from it, or a plain caption when there is no picture ([#1](https://github.com/eduardoabreu81/ideogram-forge-neo/issues/1), thanks to [@Saucermote](https://github.com/Saucermote))

## v0.1.0 - First Release

- **Ideogram 4 and Ideogram 4.6 dev** natively, one DiT for both, checked against Ideogram's own code
- **Ideogram 4's guidance as Ideogram runs it** - the negative pass on the picture alone with the unconditional model (or ostris' unconditional LoRA), and the last steps at guidance 3
- **Edits with Ideogram 4.6** - the img2img picture and ImageStitch's, at their own sizes on the model's grid, edits at the picture's size, and Snapback
- **Magic Prompt on your own GPU** - Ideogram 4.6's Magic Prompt LoRA on the text encoder that is already loaded: JSON captions for text-to-image and instruction captions for edits, with the pictures
- **RTX 20 and older** - an exact float16 path for cards without bf16
- **JSON captions checked and put in the trained order**, with Ideogram's own verifier, and drawn with the mouse in [Regional Boxes](https://github.com/eduardoabreu81/sd-regional-boxes-neo) 0.7.0
- **A LoRA in a box acts only inside it** - a `<lora:...>` tag in one element of the caption keeps that LoRA to the element's box and words
- Ideogram's schedules, the **Ideogram** UI preset and Ideogram 4.6's own settings switched to by themselves
- **LoRAs that do not burn under Ideogram 4's guidance** - your LoRAs reach the unconditional model too
- **Magic Prompt's 🎲 Another version and ↩ Restore original**, and a Magic Prompt route in Forge's API
- **Smaller files**: GGUF for Ideogram 4 and its unconditional model, PotatoForge's W5A8 / W6A8 / W4A8 quants of Ideogram 4.6
