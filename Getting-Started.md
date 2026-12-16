# Getting Started

From an empty Forge Neo to your first Ideogram picture. On reForge, see [reForge](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/reForge).

## 1. Install the extension

1. Use an up-to-date **Forge Neo** (the `neo` branch)
2. **Extensions → Install from URL**, paste `https://github.com/eduardoabreu81/ideogram-forge-neo` and click **Install**
3. Restart Forge. The console says:

```
[Ideogram] native backend 0.3.0 enabled (Ideogram 4 and 4.6; torch ...)
```

If it says the extension is disabled instead, the console line tells you why (an old Forge Neo, or another Ideogram extension installed: keep only one).

## 2. Download the files

You need four files for Ideogram 4.6, or for Ideogram 4 (or both: they share the text encoder and the autoencoder). The full list, with the smaller and the optional files, is in [Models and Files](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Models-and-Files).

| File | Folder | Size |
| :--- | :--- | :--- |
| `ideogram_4.6_int8_convrot.safetensors` (4.6) or `ideogram4_int8_convrot.safetensors` (4) | `models/Stable-diffusion` | 9.6 GB |
| `qwen3vl_8b_fp8_scaled.safetensors` | `models/text_encoder` | 10.6 GB |
| `flux2-vae.safetensors` | `models/VAE` | 0.3 GB |
| `ideogram4_unconditional_int8_convrot.safetensors` (Ideogram 4 only, recommended) | `models/Stable-diffusion` | 9.6 GB |

Comfy-Org/Ideogram-4 downloads without signing in. Ideogram's own repository for 4.6, ideogram-ai/Ideogram-4.6-dev-Comfy, is gated: open it on Hugging Face while signed in and accept the license once before downloading (or use the public copy listed in [Models and Files](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Models-and-Files)).

## 3. Select them

1. **UI Preset**: `Ideogram` (`ideogram` on an older Forge Neo)
2. **Checkpoint**: the Ideogram file
3. **VAE / Text Encoder**: `qwen3vl_8b_fp8_scaled` **and** `flux2-vae` (both)

Selecting an Ideogram 4.6 checkpoint sets **Steps 12, CFG 1, Schedule type Ideogram 4.6** for you; selecting Ideogram 4 sets them back to **20, 7, Ideogram 4 Default**.

## 4. Generate

Write a prompt and click **Generate**. A good first one:

```
A vintage travel poster for a seaside town, a white lighthouse on the rocks, the title "BLUE HARBOR" across the top in bold orange letters, flat screen-printed style
```

On a 48 GB card a 1024x1024 picture takes about 12 seconds with Ideogram 4.6 and about 40 seconds with Ideogram 4 ([Performance and Memory](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Performance-and-Memory)).

## 5. Next steps

- Get more out of a short idea: [Magic Prompt](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Magic-Prompt)
- Place things exactly: [Layout with Boxes](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Layout-with-Boxes)
- Change a picture you already have: [Editing](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Editing)
- Every option: [Settings](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Settings)
