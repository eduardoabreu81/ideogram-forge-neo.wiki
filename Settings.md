# Settings

Everything is under **Settings → Extensions → Ideogram**. The defaults follow Ideogram's own pipeline; you rarely need to change them. Changes apply from the next generation. On [reForge](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/reForge) the page is **Settings → Ideogram** and has the options of Ideogram 4's guidance, the LoRAs per box and the JSON captions.

## Ideogram 4.6: editing and references

| Setting | Default | What it does |
| :--- | :--- | :--- |
| **[Ideogram 4.6] Enable Reference** | on | The img2img picture and ImageStitch's pictures are pictures to edit or combine. Off: img2img works as plain image-to-image (noise and denoise) |
| **[Ideogram 4.6] Edit at the picture's own size** | on | An edit at Denoising strength 1 is made at the edited picture's size on the 32-pixel grid and brought back to that size, whatever Width and Height say - as Ideogram's pipeline does. Off: Forge's Width and Height |
| **[Ideogram 4.6] ImageStitch pictures at their own size** | on | Each reference keeps its own size on the grid, up to 4096x4096 pixels. Off: Forge's **Maximum Side Length for Reference Images** |
| **[Ideogram 4.6] Its own sampling settings** | on | Selecting a 4.6 checkpoint sets Steps 12, CFG 1 and Schedule type Ideogram 4.6 when they still hold Ideogram 4's values, and back. Values you set yourself are kept |
| **[Ideogram 4.6] Snapback** | on | After an edit, every pixel the edit did not change comes back from the original ([Editing](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Editing#snapback)). Turn it off for edits that restyle the whole picture |
| **[Ideogram 4.6] Snapback change threshold** | 15 | How different a pixel must be (0-255) to count as changed |
| **[Ideogram 4.6] Snapback blur** | 8 | Blur of the difference before the threshold: ignores grain |
| **[Ideogram 4.6] Snapback feather** | 60 | Width in pixels of the blend around each change |
| **[Ideogram 4.6] Snapback shade match** | on | Shifts the edit's colours to match the original just outside the changed areas |

## Ideogram 4: guidance

| Setting | Default | What it does |
| :--- | :--- | :--- |
| **[Ideogram 4] Ideogram's guidance** | on | The negative pass runs on the picture alone with the unconditional weights below, as Ideogram 4's pipeline does. Without unconditional weights, the negative prompt runs as usual |
| **[Ideogram 4] Unconditional weights** | Automatic | The unconditional model (a `.safetensors` or `.gguf` with "uncond" in its name, in a checkpoint folder) or ostris' LoRA (in the LoRA folder). Automatic takes the full model when there is one, else the LoRA |
| **[Ideogram 4] Unconditional LoRA strength** | 1 | Strength of ostris' LoRA when it is used |
| **[Ideogram 4] The prompt's LoRAs in the unconditional model too** | on | Your LoRAs act in both passes of the guidance, regional ones in their boxes. Off: as diffusers runs it, LoRAs act in the main pass only and the guidance multiplies their effect about 7 times ([LoRAs](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/LoRAs#loras-and-ideogram-4s-guidance)) |
| **[Ideogram 4] Polish steps** | on | The last steps run at a lower guidance, as in Ideogram's presets |
| **[Ideogram 4] Polish guidance** | 3 | The guidance of those steps; used only when CFG is above it |
| **[Ideogram 4] Polish step count** | -1 | -1 follows Ideogram's presets: one step in 16 (1 of 12, 2 of 20, 3 of 48) |

## Captions, LoRAs and Magic Prompt

| Setting | Default | What it does |
| :--- | :--- | :--- |
| **[Ideogram] Regional LoRA** | on | A `<lora:...>` tag inside an element of a JSON caption acts only in that element's box ([LoRAs per Box](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/LoRAs-per-Box)) |
| **[Ideogram] Check JSON captions** | on | A JSON prompt is put in the trained key order and checked with Ideogram's caption verifier; problems are listed in the console |
| **[Ideogram] Magic Prompt temperature** | 0.7 | Higher writes more varied captions; 0 always writes the same one |
| **[Ideogram] Magic Prompt maximum length** | 2048 | Tokens the caption may take |

## Forge's own settings that matter

| Where | Setting | |
| :--- | :--- | :--- |
| Top bar | **UI Preset** `Ideogram` (`ideogram` on an older Forge Neo) | Ideogram 4's sampler, schedule, steps and CFG |
| Top bar | **VAE / Text Encoder** | both `qwen3vl_8b_...` and `flux2-vae` |
| Settings → Stable Diffusion | **Prompt comments** | may stay on: a JSON caption's `#` colours are recovered ([Troubleshooting](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Troubleshooting#image-blocked-by-safety-filter)) |
