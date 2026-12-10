# Ideogram 4 or 4.6

The extension runs both. They share the text encoder, the autoencoder and the caption format, so you can switch checkpoints and keep your prompts.

![The same prompts with Ideogram 4 and Ideogram 4.6: a street photo, a chalkboard menu, a four-panel comic, a wristwatch and a travel poster](media/4-vs-46.jpg)

*The same prompts and seeds. Ideogram 4: 20 steps, CFG 7 with the unconditional model. Ideogram 4.6: 12 steps, CFG 1. Times on an A40, the model already loaded.*

## At a glance

| | Ideogram 4 | Ideogram 4.6 dev |
| :--- | :--- | :--- |
| Makes | text-to-image | text-to-image, **edits**, **combines pictures** |
| Settings | 20 steps, CFG 7, Ideogram 4 Default (or Turbo 12, Quality 48) | 12 steps, CFG 1, Ideogram 4.6 |
| Time at 1024x1024 (A40) | ~36-38 s | **~12-14 s** |
| Guidance | needs the unconditional model or ostris' LoRA for its best results | none |
| Text | large text right; small filler text on busy designs | large and small text right, only what you asked |
| Looks | richer contrast, more "photographic" grain | cleaner, brighter, very polished |
| People | often draws its "Image blocked by safety filter" placeholder for portraits ([below](#portraits)) | portraits as asked |
| LoRAs | many on Hugging Face and Civitai | few yet; Ideogram 4 LoRAs have little effect on it |
| Files | Comfy-Org/Ideogram-4, open | ideogram-ai/Ideogram-4.6-dev-Comfy, gated (public copy available) |
| License | Ideogram Non-Commercial | Ideogram 4.6 Non-Commercial (commercial use under US$1M yearly revenue, no hosting as a service) |

## Portraits

![A woman on a Lisbon street and a close-up portrait with Ideogram 4 and Ideogram 4.6: Ideogram 4 drew the street photo but the grey "Image blocked by safety filter" picture for the close-up; Ideogram 4.6 drew both](media/portraits-4-vs-46.jpg)

Ideogram 4 often draws a grey "Image blocked by safety filter" picture instead of a portrait. In our tests it did so for three of five ordinary prompts of a young woman (a beauty close-up, a cafe scene, an anime illustration), and for a chalkboard menu at three seeds of four; Ideogram 4.6 drew all of them. It is the model's own behaviour - it learned that picture for captions that were blocked in its training - and guidance makes it stronger. The extension does not change it. For people, use Ideogram 4.6, or try another seed or wording with Ideogram 4.

![Six portraits made with Ideogram 4.6: a fashion editorial in Lisbon, a beauty close-up, a magazine cover, a cinematic cafe scene, an anime illustration and a woman laughing on a pier](media/portraits.jpg)

*Ideogram 4.6, 12 steps, seed 14, plain-text prompts: see [Examples](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Examples#portraits).*

## Which one?

- **Start with Ideogram 4.6**: three times faster, it edits, it follows prompts and layouts closely, and it draws people
- **Use Ideogram 4** for its LoRAs (styles, TurboTime) and its look, or when you want its Turbo / Quality schedules
- **Use both**: make the picture with Ideogram 4 and a LoRA, then edit it with Ideogram 4.6 ([Editing](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Editing))

## Switching

Select the other checkpoint. With **[Ideogram 4.6] Its own sampling settings** on (the default), Steps, CFG and Schedule type follow: 12 / 1 / Ideogram 4.6 for 4.6, 20 / 7 / Ideogram 4 Default for 4. Values you set yourself are kept. Each switch loads the new model, which takes a minute on the first generation.
