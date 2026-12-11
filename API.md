# API

Start Forge with `--api` to use Ideogram from scripts, other programs or agents. Generation goes through Forge's usual routes; Magic Prompt has a route of its own.

## Generating

`POST /sdapi/v1/txt2img` and `/sdapi/v1/img2img` work as for any model. Select the Ideogram checkpoint and both modules first:

```python
import requests

URL = "http://127.0.0.1:7860"
requests.post(f"{URL}/sdapi/v1/options", json={
    "sd_model_checkpoint": "ideogram_4.6_int8_convrot.safetensors",
    "forge_additional_modules": ["<forge>/models/text_encoder/qwen3vl_8b_fp8_scaled.safetensors",
                                 "<forge>/models/VAE/flux2-vae.safetensors"],
    "forge_preset": "Ideogram",  # "ideogram" on an older Forge Neo
})
picture = requests.post(f"{URL}/sdapi/v1/txt2img", json={
    "prompt": "a chalkboard menu for a coffee shop called \"Aurora Coffee\"",
    "steps": 12, "cfg_scale": 1, "sampler_name": "Euler", "scheduler": "Ideogram 4.6",
    "width": 1024, "height": 768, "seed": 7,
}).json()["images"][0]   # base64 PNG
```

`GET /sdapi/v1/sd-modules` lists the module paths Forge expects in `forge_additional_modules`.

- **Ideogram 4**: `"steps": 20, "cfg_scale": 7, "scheduler": "Ideogram 4 Default"`. Its guidance uses the unconditional model chosen in the settings; set `"ideogram_unconditional"` through `/sdapi/v1/options` to pick another
- **Editing with Ideogram 4.6**: `/sdapi/v1/img2img` with `"init_images": [<base64>]`, `"denoising_strength": 1` and the instruction as the prompt. The edit is made at the picture's own size; Snapback runs as in the UI
- **Several pictures**: add ImageStitch's pictures with `"alwayson_scripts": {"ImageStitch Integrated": {"args": [true, [<base64>, ...]]}}`
- Any option of the [Settings](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Settings) page can be set through `/sdapi/v1/options` with its name: `ideogram_snapback`, `ideogram_guidance`, `ideogram_polish`, ...

## Magic Prompt

`POST /ideogram/v1/magic-prompt`

```json
{"prompt": "a cozy bakery at night with a neon sign that says OPEN", "width": 1344, "height": 768, "seed": -1}
```

returns

```json
{"caption": "{\"high_level_description\":\"...\", ...}", "seed": 1234567}
```

- `width` and `height` give the aspect ratio the caption is written for (optional)
- `seed`: the same seed writes the same caption; `-1` picks one and returns it
- `images`: a list of base64 pictures. With an Ideogram 4.6 checkpoint selected, the route writes an **edit instruction** for the first picture (the others are references) instead of a text-to-image caption
- The selected checkpoint must be Ideogram's; the route loads it if Forge has not yet, and waits for Forge's queue like a generation
- Errors: `409` when the selected checkpoint is not Ideogram, `404` when the Magic Prompt LoRA is missing (the message says where to get it), `422` when the model wrote no usable caption (try another seed)

A text-to-image caption takes about 90-120 seconds on an A40 (two writing steps); an edit instruction about 25 seconds.
