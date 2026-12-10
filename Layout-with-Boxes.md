# Layout with Boxes

Give an element of a JSON caption a `bbox` and Ideogram puts it there. You can type the numbers, or draw the boxes with the mouse in [Regional Boxes](https://github.com/eduardoabreu81/sd-regional-boxes-neo).

![The same balloon caption three times with the balloon's box moved: top left, middle, bottom right; the balloon follows its box each time and the word HERE stays in its own box on the floor](media/layout-boxes.jpg)

*Ideogram 4.6, seed 21, one caption with the balloon's box moved. The yellow box is the balloon's, the blue one the text's.*

<details>
<summary>The caption (top-left version)</summary>

```json
{"high_level_description":"A minimalist studio photograph of a single red balloon in front of a plain wall.","style_description":{"aesthetics":"minimalist, clean","lighting":"soft even studio light","medium":"photograph","art_style":"product photography"},"compositional_deconstruction":{"background":"A smooth pale blue studio wall filling the frame, a light grey floor at the very bottom.","elements":[{"type":"obj","bbox":[60,60,420,360],"desc":"A glossy red latex balloon on a thin white string."},{"type":"text","bbox":[880,300,950,700],"text":"HERE","desc":"Small black sans-serif word printed on the floor."}]}}
```

The middle version has `"bbox":[300,350,700,650]` for the balloon, the bottom-right one `"bbox":[420,640,800,940]`.

</details>

## How boxes work

- `bbox` is `[ymin, xmin, ymax, xmax]` on a 0 to 1000 grid: **top, left, bottom, right**, whatever the picture's size or shape
- Boxes may overlap; the model decides what is in front from the descriptions
- A `text` element's box sets where the words go and roughly how large they are
- Give boxes that make sense in the scene: a box that asks a thing to float where it cannot stand may be followed loosely
- Elements without a box are placed by the model
- Both Ideogram 4 and 4.6 follow boxes; the figures on [Writing Prompts and JSON Captions](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Writing-Prompts-and-JSON-Captions#json-captions) show a poster and a four-panel comic laid out this way

## Drawing the boxes

[Regional Boxes](https://github.com/eduardoabreu81/sd-regional-boxes-neo) 0.7.0 or newer has an **Ideogram** format. With an Ideogram checkpoint selected it switches to it by itself (the panel says `→ Ideogram: JSON caption`).

1. Open the **Regional Boxes** accordion
2. Write the whole picture in **Scene** and what fills it in **Background**
3. Drag on the frame to draw a box, choose **object** or **text**, and describe it (and write the words for a text box)
4. Optional: **Colors** next to a box adds a palette; **+ LoRA** puts a LoRA in that box only ([LoRAs per Box](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/LoRAs-per-Box))
5. **Write to prompt** turns it all into the caption, in the prompt box

**Read from prompt** loads a caption back into the boxes. It also loads a caption Magic Prompt wrote: its elements come without boxes, each with a **Draw** button to place it.

> [!TIP]
> **Magic Prompt first, boxes after.** Magic Prompt writes a new caption from scratch, without boxes. Write your idea, let Magic Prompt turn it into a caption, then read it into Regional Boxes and place the elements. If you run Magic Prompt again on a caption that had boxes, **↩ Restore original** in the Ideogram accordion brings it back.

**Show the last picture behind the boxes** lets you draw over the picture you just made, to move one thing and generate again with the same seed.
