# Models and Files

Every file the extension uses, where it goes, and which one to pick. The extension recognizes the Ideogram version from the file itself: the name does not matter.

## Contents

- [The diffusion model](#the-diffusion-model)
- [Text encoder and autoencoder](#text-encoder-and-autoencoder)
- [Ideogram 4's unconditional model](#ideogram-4s-unconditional-model)
- [Magic Prompt](#magic-prompt)
- [LoRAs](#loras)
- [Which formats load](#which-formats-load)
- [Licenses](#licenses)

---

## The diffusion model

Folder: `models/Stable-diffusion`.

| Model | File | Size | Where |
| :--- | :--- | :--- | :--- |
| **Ideogram 4** | `ideogram4_int8_convrot.safetensors` - recommended | 9.6 GB | [Comfy-Org/Ideogram-4](https://huggingface.co/Comfy-Org/Ideogram-4) |
| | `ideogram4_fp8_scaled.safetensors` | 9.3 GB | Comfy-Org/Ideogram-4 |
| | `ideogram4_nvfp4_mixed.safetensors` (RTX 50) | 5.5 GB | Comfy-Org/Ideogram-4 |
| | `ideogram4-Q4_0.gguf` | 5.6 GB | [leejet/ideogram-4-GGUF](https://huggingface.co/leejet/ideogram-4-GGUF) |
| **Ideogram 4.6 dev** | `ideogram_4.6_int8_convrot.safetensors` - recommended | 9.6 GB | [ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) (gated) |
| | `ideogram_4.6_bf16.safetensors` | 18.6 GB | ideogram-ai/Ideogram-4.6-dev-Comfy |
| | `ideogram46_dev_int8_convrot.safetensors` | 9.9 GB | [AI-Joe-git/Ideogram-4.6-dev-ComfyUI-INT8](https://huggingface.co/AI-Joe-git/Ideogram-4.6-dev-ComfyUI-INT8) - a public copy, no sign-in |
| | `ideogram_4.6_mixed_6p5.safetensors` (W5A8 / W6A8 / W4A8 per layer) | 7.0 GB | [PotatoForge/Ideogram-4.6-dev-Mixed-INT-Quants](https://huggingface.co/PotatoForge/Ideogram-4.6-dev-Mixed-INT-Quants), also [on Civitai](https://civitai.com/models/3078955) |
| | `ideogram_4.6_w4a8.safetensors` | 5.7 GB | PotatoForge/Ideogram-4.6-dev-Mixed-INT-Quants |

INT8 ConvRot keeps the quality of bf16 at half the size and is fast on any NVIDIA card from the RTX 20 series on; it is what every picture in this wiki used.

## Text encoder and autoencoder

| What | File | Folder |
| :--- | :--- | :--- |
| Text encoder (both versions) | `qwen3vl_8b_fp8_scaled.safetensors` (10.6 GB) or `qwen3vl_8b_nvfp4` (6.3 GB, RTX 50) from Comfy-Org/Ideogram-4; `qwen3vl_8b_int8_convrot` (9.4 GB) or `qwen3vl_8b_bf16` (17.5 GB) from Ideogram-4.6-dev-Comfy | `models/text_encoder` |
| Autoencoder (both versions) | `flux2-vae.safetensors` (0.3 GB) from either repository - the stock FLUX.2 autoencoder | `models/VAE` |

Select **both** under **VAE / Text Encoder**. The extension applies Ideogram's own latent statistics to the stock `flux2-vae`; without them pictures would come out grainy, so do not swap in another VAE.

## Ideogram 4's unconditional model

Ideogram 4's guidance runs a second model that sees the picture alone. You have two choices ([Guidance and Schedules](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Guidance-and-Schedules)):

| File | Folder | Size | |
| :--- | :--- | :--- | :--- |
| `ideogram4_unconditional_int8_convrot.safetensors` (or `_fp8_scaled` 9.3 GB, `_nvfp4_mixed` 5.5 GB), Comfy-Org/Ideogram-4 | `models/Stable-diffusion` | 9.6 GB | the reference; needs memory for two models |
| `ideogram4_uncond-Q4_0.gguf`, leejet/ideogram-4-GGUF | `models/Stable-diffusion` | 5.6 GB | with the GGUF main model |
| `ideogram_4_unconditional_lora_r16.safetensors`, [ostris/ideogram_4_unconditional_lora](https://huggingface.co/ostris/ideogram_4_unconditional_lora) | `models/Lora` | 109 MB | a light stand-in: the difference between the two models as a LoRA |

With neither, Ideogram 4 uses the negative prompt like any other model. Ideogram 4.6 needs none of this.

## Magic Prompt

| File | Folder | Size |
| :--- | :--- | :--- |
| `qwen3vl_8b_ideogram_4.6_magic_prompt_lora_bf16.safetensors`, from the `loras` folder of ideogram-ai/Ideogram-4.6-dev-Comfy (gated) | `models/Lora` | 0.84 GB |
| or `ideogram46_magic_prompt_bf16.safetensors` from the public copy AI-Joe-git/Ideogram-4.6-dev-ComfyUI-INT8 | `models/Lora` | 1.7 GB |

Any `.safetensors` with "magic" and "prompt" in its name is found. It works with Ideogram 4 too: both use the same text encoder. See [Magic Prompt](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Magic-Prompt).

## LoRAs

LoRAs for Ideogram 4 go in `models/Lora` and are used with `<lora:name:strength>` as usual; both the ComfyUI and the diffusers key layouts load. Some made for Ideogram 4:

- [ostris/ideogram_4_turbotime_lora](https://huggingface.co/ostris/ideogram_4_turbotime_lora) - 4 to 8 steps, no CFG
- [linoyts/ideogram4-yarn-art-bf16](https://huggingface.co/linoyts/ideogram4-yarn-art-bf16) - yarn art style, trigger `yarn art style` (the one in this wiki's examples)

See [LoRAs](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/LoRAs) for what to expect, including with Ideogram 4.6.

## Which formats load

| Format | Ideogram 4 | Ideogram 4.6 | Notes |
| :--- | :---: | :---: | :--- |
| bf16 | ✅ | ✅ | ComfyUI and diffusers key layouts |
| fp8 scaled | ✅ | ✅ | |
| INT8 ConvRot | ✅ | ✅ | recommended |
| NVFP4 mixed | ✅ | - | RTX 50 |
| W5A8 / W6A8 / W4A8 (PotatoForge) | - | ✅ | needs an up-to-date Forge Neo |
| GGUF | ✅ | - | see [Performance and Memory](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Performance-and-Memory) |

## Licenses

The weights are not part of the extension.

- **Ideogram 4**: Ideogram Non-Commercial Model Agreement
- **Ideogram 4.6 dev**: Ideogram 4.6 Non-Commercial agreement - non-commercial use, and commercial use under US$1M of yearly revenue (affiliates included), but not offering the model as a service
- The LoRAs and the copies above follow the license of the model they were made from

Read each license before you use the models or what they make.
