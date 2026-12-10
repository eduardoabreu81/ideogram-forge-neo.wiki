# Writing Prompts and JSON Captions

Ideogram reads two kinds of prompt: **plain text**, like any model, and **JSON captions**, the structured descriptions it was trained on. Plain text is quicker to write; a JSON caption lets you say exactly what goes where, which colours to use and what each piece of text says.

## Contents

- [Plain prompts](#plain-prompts)
- [JSON captions](#json-captions)
- [The caption's parts](#the-captions-parts)
- [Boxes](#boxes)
- [What the extension does with a caption](#what-the-extension-does-with-a-caption)
- [Edit captions](#edit-captions)
- [Getting a caption without writing one](#getting-a-caption-without-writing-one)

---

## Plain prompts

Write the picture as you would describe it to a person: the subject, the setting, the light, the medium, and any text in quotes.

```
Studio product shot of a minimalist titanium wristwatch with a deep green dial, lying on a slab of dark slate with a few drops of water. Soft rim light, crisp reflections on the sapphire glass, the brand name "VERDANT" printed small on the dial. Clean commercial photography.
```

- Longer is better: both models were trained on long, precise descriptions
- Put every piece of text in quotes and say where it goes
- Prompt emphasis such as `(word:1.2)` is not applied
- Ideogram 4.6 needs no negative prompt; with Ideogram 4 the negative prompt is only used when its guidance is off ([Guidance and Schedules](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Guidance-and-Schedules))

## JSON captions

![A poster and a comic strip with the boxes of their JSON captions drawn over them: every title, object and speech bubble landed in its box](media/json-caption.jpg)

*Ideogram 4.6, the boxes of each caption drawn over the picture. Every title, object and speech bubble lands in its box.*

<details>
<summary>The poster's caption</summary>

```json
{"high_level_description":"A vintage travel poster for a seaside town, with a bold title and a white lighthouse.","style_description":{"aesthetics":"retro travel poster, clean shapes","lighting":"warm late-afternoon sun","medium":"graphic design","art_style":"flat screen-printed illustration, limited palette","color_palette":["#F2E3C6","#1F5F8B","#E8603C","#2B2B2B"]},"compositional_deconstruction":{"background":"A calm blue sea under a cream sky, a rocky coast at the bottom.","elements":[{"type":"text","bbox":[40,100,200,900],"text":"BLUE HARBOR","desc":"Large bold orange sans-serif title across the top."},{"type":"obj","bbox":[260,380,900,640],"desc":"A white lighthouse with a red top on the rocks."},{"type":"text","bbox":[880,250,960,750],"text":"VISIT THE COAST","desc":"Small dark uppercase subtitle at the bottom."}]}}
```

</details>

<details>
<summary>The comic strip's caption</summary>

```json
{"high_level_description":"A four-panel comic strip about a cat who tries to catch a red laser dot.","style_description":{"aesthetics":"clean newspaper comic strip","lighting":"flat","medium":"digital comic","art_style":"bold ink outlines, flat colors","color_palette":["#FFFFFF","#111111","#E63946","#F4A261"]},"compositional_deconstruction":{"background":"Four equal panels side by side with white gutters.","elements":[{"type":"obj","bbox":[50,20,950,245],"desc":"Panel 1: an orange cat crouching, staring at a red laser dot on the floor."},{"type":"text","bbox":[60,30,200,235],"text":"WHAT IS THAT?","desc":"Speech bubble above the cat."},{"type":"obj","bbox":[50,265,950,490],"desc":"Panel 2: the cat leaps through the air toward the dot."},{"type":"obj","bbox":[50,510,950,735],"desc":"Panel 3: the cat crashes into a wall, the dot now on its own head."},{"type":"obj","bbox":[50,755,950,980],"desc":"Panel 4: the cat sits proudly pretending nothing happened."},{"type":"text","bbox":[60,765,200,970],"text":"I MEANT TO DO THAT.","desc":"Speech bubble above the cat."}]}}
```

</details>

Paste the caption into the prompt box as it is, on one line or several.

## The caption's parts

| Key | What it holds |
| :--- | :--- |
| `high_level_description` | The whole picture in a sentence or two |
| `style_description` | `aesthetics`, `lighting`, `medium`, `art_style`, and `color_palette`: a list of `#RRGGBB` colours the picture keeps to |
| `compositional_deconstruction` | `background`: what fills the picture behind everything; `elements`: the things and texts in it |
| each element | `type`: `obj` for a thing, `text` for text; `text`: the exact words (text elements); `desc`: what it looks like; `bbox`: where it goes (optional) |

All keys except `high_level_description` are optional. Elements without a `bbox` are placed by the model.

## Boxes

A `bbox` is `[ymin, xmin, ymax, xmax]` on a 0 to 1000 grid, whatever the picture's size: `[0, 0, 1000, 1000]` is the whole picture, `[0, 0, 500, 500]` its top-left quarter. **Note the order: top, left, bottom, right.** See [Layout with Boxes](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Layout-with-Boxes) for examples, and draw them with the mouse in [Regional Boxes](https://github.com/eduardoabreu81/sd-regional-boxes-neo) instead of typing numbers.

## What the extension does with a caption

Before the caption is encoded, the extension puts it in the exact form the model was trained on:

- the keys in Ideogram's order, whatever order you wrote them in
- colours as upper-case `#RRGGBB`, boxes as whole numbers on the grid
- minified, on one line

Then Ideogram's own caption verifier checks it, and what it finds wrong is listed in the console (an unknown key, a box outside the grid, ...). The generation goes on either way. Turn this off with **[Ideogram] Check JSON captions**.

- **Text after the caption** (a LoRA's trigger words, `<lora:...>` tags) is kept after it
- **`#` colours and Forge's prompt comments**: Forge reads `#` as the start of a comment and would cut the caption at the first colour. The extension takes the caption as you wrote it instead, and says so in the console
- A **LoRA tag inside an element's `desc`** keeps that LoRA to the element's box: [LoRAs per Box](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/LoRAs-per-Box)

## Edit captions

Edits with Ideogram 4.6 can take an **instruction caption** instead of a sentence: the change, the content and style that change, and the content and style that stay. Magic Prompt writes them for you from a short request ([Magic Prompt](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Magic-Prompt#edits)).

```json
{"instruction_caption":{"high_level_instruction":"Make the sky stormy, with lightning.","content_change_instructions":[{"type":"background_variation","desc":"Replace the sunset sky with dark storm clouds and bright lightning bolts."}],"content_that_stay_the_same":[{"type":"object_reference:object_same","desc":"The dunes, the lagoons and the walking figure."}]}}
```

## Getting a caption without writing one

- **✨ Magic Prompt** writes a full caption from a short idea: [Magic Prompt](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Magic-Prompt)
- **Regional Boxes** writes one from boxes you draw: [Layout with Boxes](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Layout-with-Boxes#drawing-the-boxes)
- Both together: Magic Prompt first, then draw the boxes for the elements it wrote
