# Text Rendering

Typography is what Ideogram is known for: titles, signs, labels, menus, speech bubbles and covers, spelled right and laid out like design work.

![A WANDER travel magazine cover and a HOPSCOTCH beer can with Ideogram 4.6, the same cover with Ideogram 4, and an OPEN 24 HOURS neon sign with each model](media/text-rendering.jpg)

*Plain-text prompts, no JSON. Ideogram 4.6: 12 steps, CFG 1. Ideogram 4: 20 steps, CFG 7 with the unconditional model. Seed 5.*

<details>
<summary>Prompts</summary>

```
A travel magazine cover. The masthead at the top says "WANDER" in huge white serif letters. A woman in a yellow raincoat stands on a cliff above a fjord. Cover lines on the left: "52 PLACES TO GO THIS YEAR", "THE QUIET SIDE OF NORWAY", "CHEAP FLIGHTS, BIG TRIPS". A barcode and "SPRING 2027" at the bottom.
```

```
Studio product photo of a craft beer can on wet black stone. The label is teal with an illustrated hop cone and says "HOPSCOTCH" in bold cream letters, with "HAZY IPA" and "6.5% ABV" below. Water droplets, rim light.
```

```
A rainy alley at night, a pink and blue neon sign on a brick wall says "OPEN 24 HOURS", reflections in the puddles, a cat silhouette under the sign, cinematic photograph.
```

</details>

What to notice:

- **Both models spell large text right**: the masthead, the cover lines you asked for, the label, the neon sign
- **Ideogram 4.6 writes only what you asked**. Ideogram 4 tends to fill a cover with small extra lines of made-up words: fine at a glance, unreadable up close
- **Reflections and small background text** are where both slip ("24 Hone" in the puddle)

## Tips

- **Quote every piece of text** and say where it goes: `the sign above the door says "OPEN LATE"`
- **Describe the lettering**: "huge white serif letters", "hand-lettered chalk", "bold cream sans-serif"
- **Larger text is more reliable** than small print. Give small text its own line in the prompt, or its own element in a JSON caption
- **For exact layouts use a JSON caption** with one `text` element per line and a box for each ([Layout with Boxes](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Layout-with-Boxes)). The comic strip and the poster on [Writing Prompts and JSON Captions](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Writing-Prompts-and-JSON-Captions#json-captions) were made this way
- **Ideogram 4 needs its guidance for text**: at CFG 1 the letters break ([Guidance and Schedules](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Guidance-and-Schedules#ideogram-4s-guidance))
- **A word came out wrong?** Another seed usually fixes it; so does fixing it with an [edit](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Editing#writing-edit-instructions) in Ideogram 4.6: `Replace the words "..." on the sign with "..."`
- **Accented letters** (ã, ç, é) came out right with Ideogram 4.6 in our tests; English is the most reliable, and other alphabets were not tested
- **Prompt emphasis** such as `(word:1.2)` is not applied

More examples: the chalkboard menu on [Home](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki), the BLUE HARBOR poster on [Guidance and Schedules](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Guidance-and-Schedules), the signs on [Magic Prompt](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Magic-Prompt).
