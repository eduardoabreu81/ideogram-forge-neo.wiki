# reForge

The extension also runs on **[reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge)** (Panchovix, Gradio 6). reForge loads Ideogram 4 and 4.6 itself, on ComfyUI's code; the extension adds what its own Ideogram lacks and changes no reForge file. With the same seed the two WebUIs draw nearly the same picture.

## What each part does

| | reForge alone | With the extension |
| :--- | :--- | :--- |
| JSON captions with `#` colours | cut at the first colour, as a prompt comment | read as you wrote them, checked and in Ideogram's order |
| Ideogram 4's guidance | the negative prompt | the unconditional model or ostris' LoRA, and the polish steps |
| Ideogram 4's schedules | one flow schedule for every size | Turbo, Default and Quality, which follow the picture's size |
| Ideogram 4's latent statistics | the autoencoder's | Ideogram's |
| Magic Prompt | Ideogram 4.6 | Ideogram 4 too |
| LoRAs per box | no | yes, with both models |
| LoRAs with `transformer.` names (diffusers, ai-toolkit) | not read | read |
| Edits with Ideogram 4.6 | yes, but ignored with the seed that made the picture | any seed |

Reference pictures, Snapback and Ideogram 4.6's own schedule are reForge's. The float16 path for RTX 20 and older cards is Forge Neo only.

## Setting it up

1. **Extensions → Install from URL**: `https://github.com/eduardoabreu81/ideogram-forge-neo`, then restart. The console says `[Ideogram] reForge: ...`
2. Put the files in the folders listed in [Models and Files](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Models-and-Files)
3. Pick the checkpoint and, under **SD VAE**, `flux2-vae.safetensors`. Leave **Text Encoder** on **Automatic**
4. Click **Family defaults** for the model's steps and CFG. For Ideogram 4 pick **Euler** and **Ideogram 4 Default**

The options are under **Settings → Ideogram**.

## JSON captions with colours

![A burger poster and a beach volleyball poster, each without the extension, gray and with the words Image blocked by safety filter, and with it, with the title, colours and layout of the caption](media/reforge-json-colors.jpg)

*reForge, Ideogram 4 INT8, seed 42. Each pair: without the extension, and with it.*

## Magic Prompt

Write a short prompt and click **Enhance prompt** under **Prompt enhancer**. Set **Max tokens** to 2048 first: it starts at 512, and a caption is often longer. The [Magic Prompt LoRA](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Models-and-Files) goes in `models/Lora`, where reForge finds it by its name.

![A pirate bakery and a robot watering plants, each from the short prompt as it is and after Magic Prompt](media/reforge-magic-prompt.jpg)

*reForge, Ideogram 4 INT8, seed 42: "poster for a pirate themed bakery called CAPTAIN CRUMB" and "a small robot watering plants on a city rooftop at dawn", each as it is and after Magic Prompt.*

## LoRAs per box

The tags work as on [LoRAs per Box](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/LoRAs-per-Box).

![A toucan and a sloth on a branch four times: no LoRA, the yarn-art LoRA in the toucan's box, in the sloth's box, and on the whole picture](media/reforge-lora-per-box.jpg)

*reForge, Ideogram 4 INT8 with the unconditional model, seed 42: no LoRA, the [yarn-art LoRA](https://huggingface.co/linoyts/ideogram4-yarn-art-bf16) in the toucan's box, in the sloth's box, and everywhere.*

## Editing with Ideogram 4.6

Put the pictures in reForge's **Reference images** field, in order, and write the instruction as the prompt; call them "image 1" and "image 2". No img2img needed. The edit is made at **Width** and **Height**: set them to the picture's size.

![A woman in a leather jacket, a green dragon, and the woman riding the dragon over a castle at sunset](media/reforge-two-pictures.jpg)

*reForge, Ideogram 4.6 INT8, 12 steps: "The woman from image 1 rides on the back of the dragon from image 2, flying fast over a medieval castle at sunset..."*
