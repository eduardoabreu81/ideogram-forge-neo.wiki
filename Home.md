<p align="center">
  <img src="media/banner.jpg" alt="Ideogram for Forge Neo banner"/>
</p>

# Ideogram for Forge Neo

Generate pictures with **[Ideogram 4](https://github.com/ideogram-oss/ideogram4)** and generate or edit them with **[Ideogram 4.6 dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev)** inside [Forge Neo](https://github.com/Haoming02/sd-webui-forge-classic/tree/neo) or [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge). You use the checkpoint list, the prompt box and the **Generate** button you already know; the extension runs Ideogram's own model, guidance, schedules, editing and Magic Prompt on Forge's memory management, samplers and LoRAs.

![Five pictures made with Ideogram 4.6: a street photo, a wristwatch, a chalkboard menu, a dune landscape and a four-panel comic](media/text-to-image.jpg)

## What it does

- **Text to image with sharp typography** - signs, posters, labels and comics, in plain English or in Ideogram's JSON captions ([Text Rendering](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Text-Rendering))
- **Layouts by boxes** - put each thing or line of text where you want it, by hand or with the mouse in Regional Boxes ([Layout with Boxes](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Layout-with-Boxes))
- **Edits with Ideogram 4.6** - describe the change; everything you did not mention stays pixel for pixel ([Editing](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Editing)), or combine several pictures ([Reference Pictures](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Reference-Pictures))
- **Magic Prompt on your own GPU** - a short idea becomes a full JSON caption, with Ideogram's own prompt-enhancer LoRA ([Magic Prompt](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Magic-Prompt))
- **Ideogram 4's guidance as Ideogram runs it** - the unconditional model, the polish steps and the Turbo / Default / Quality schedules ([Guidance and Schedules](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Guidance-and-Schedules))
- **LoRAs, also per box** - a style on one object only, and LoRAs that do not burn the picture under Ideogram 4's guidance ([LoRAs](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/LoRAs), [LoRAs per Box](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/LoRAs-per-Box))
- **Native Forge** - no separate program, no new tab, no extra Python packages, no Forge file changed; RTX 20 cards get an exact float16 path

## Where to start

| | |
| --- | --- |
| New here | [Getting Started](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Getting-Started), then [Writing Prompts and JSON Captions](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Writing-Prompts-and-JSON-Captions) |
| Which files to download | [Models and Files](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Models-and-Files) |
| Ideogram 4 or 4.6? | [Ideogram 4 or 4.6](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Ideogram-4-or-4.6): the same prompts with both |
| Edit a picture | [Editing](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Editing) |
| Use it on reForge | [reForge](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/reForge): what the extension adds there |
| How fast, how much memory | [Performance and Memory](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Performance-and-Memory) |
| Something went wrong | [Troubleshooting](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Troubleshooting) |
| What changed in each version | [Changelog](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Changelog) |

## About the pictures in this wiki

Every picture here was made **inside Forge Neo by this extension**, on one NVIDIA A40 (48 GB) on RunPod, with Forge Neo 2.33.1, the INT8 ConvRot files (`ideogram4_int8_convrot`, `ideogram_4.6_int8_convrot`), the `qwen3vl_8b_fp8_scaled` text encoder and `flux2-vae`. Ideogram 4 ran at 20 steps, CFG 7 with the unconditional model; Ideogram 4.6 at 12 steps, CFG 1; Euler on Ideogram's schedules, unless a caption says otherwise. The pictures on [reForge](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/reForge) were made there. Nothing was retouched. The prompts are under each figure.

> [!NOTE]
> This is an unofficial community project, not affiliated with, sponsored by or endorsed by Ideogram. The model weights are not part of the extension and each comes under its own license: see [Models and Files](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Models-and-Files#licenses).

[Repository and README](https://github.com/eduardoabreu81/ideogram-forge-neo) · [Report a problem or suggest a feature](https://github.com/eduardoabreu81/ideogram-forge-neo/issues)
