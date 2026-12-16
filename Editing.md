# Editing

Ideogram 4.6 dev edits a picture from a sentence: say what should change, and everything else stays as it was - pixel for pixel, thanks to Snapback. Editing needs an **Ideogram 4.6** checkpoint; Ideogram 4 makes new pictures only.

## Contents

- [How to edit](#how-to-edit)
- [Examples](#examples)
- [Snapback](#snapback)
- [Sizes](#sizes)
- [Writing edit instructions](#writing-edit-instructions)
- [Editing several times](#editing-several-times)
- [Any seed works](#any-seed-works)
- [Plain img2img](#plain-img2img)

---

## How to edit

1. Select an **Ideogram 4.6** checkpoint (Steps 12, CFG 1 and Schedule type Ideogram 4.6 are set for you)
2. Put the picture in **img2img**
3. Set **Denoising strength** to **1**
4. Write the change as the prompt: `Add a black cat sleeping on the windowsill. Keep everything else the same.`
5. Generate

The infotext records the edit's size and the Snapback settings, so you can tell what ran.

## Examples

![A bookstore storefront and five edits of it: the sign's text, a cat on the windowsill, snow, a watercolor version and a second picture, a poster, with the lighthouse turned blue and a sailboat added](media/editing.jpg)

*Ideogram 4.6, 12 steps, seed 1, Snapback on unless noted. Each edit is one generation from the picture on the left (the poster from its own original).*

<details>
<summary>The original picture's prompt</summary>

```
A photograph of a small bookstore storefront on a quiet cobblestone street in the evening. Warm light glows through the big front window full of books. A dark green wooden sign above the door says "THE READING NOOK" in gold serif letters. A bicycle-free sidewalk, potted plants by the door.
```

</details>

What to notice:

- **Text edits keep the lettering**: the new words take the sign's gold serif letters and its curve. Here the model also kept the word "THE" in all three seeds we tried, even when asked to replace the whole sign - check the spelling and edit again if it matters
- **Small additions blend in**: the cat takes the window's warm light and the evening's shadows
- **Everything not mentioned stays**: the cobblestones, the windows upstairs, the books on display

### Portraits

![A woman in a red dress on a Lisbon street edited three ways - an emerald green dress, platinum hair, a summer night - and a close-up portrait with round tortoiseshell glasses and gold earrings added](media/portrait-edits.jpg)

*Ideogram 4.6, seed 1. The face, the pose and the street stay; only what the instruction names changes.*

- **Clothes, accessories and colours** are the most reliable edits: the green dress and the glasses above changed nothing else
- **Hair**: the colour changed as asked, but the "pixie" cut came out long with a fringe - describe the cut in more detail, or try another seed
- **Light and time of day** with Snapback off: the sky and the lamps changed, the light on her stayed warm - a full relight is harder than a local change

## Snapback

Ideogram's pipeline runs **Snapback** after every edit, and so does this extension: it finds what the edit changed, blends that in over a feathered edge, matches its shade to the surroundings, and puts every other pixel back from the original. Without it, an edit redraws the whole picture, and repeated edits slowly drift.

![The storefront with a cat added with and without Snapback, and below a map of what changed in each case: with Snapback only the cat, without it the whole picture](media/snapback.jpg)

*The same edit and seed. The maps show the difference from the original, brightened: with Snapback only the cat changed; without it every pixel moved a little.*

**Turn Snapback off** (**[Ideogram 4.6] Snapback**) for edits that change the whole picture: a new style, a new season, new light. With Snapback on, such an edit is mostly undone, because almost every pixel counts as "unchanged enough" to come back:

![A snowy-evening edit with Snapback on, where only part of the sidewalk turned white, and with Snapback off, where the snow covers the street, the sign and the window sills](media/snapback-global.jpg)

The threshold, blur, feather and shade match are under [Settings](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Settings#ideogram-46-editing-and-references). With the stand-alone [Snapback](https://github.com/aoleg/sd-forge-neo-Snapback) extension installed, it does the work and this extension hands it the original picture and the edit's region.

## Sizes

An edit is made at **the picture's own size** on the model's 32-pixel grid, then brought back to the picture's size - whatever Width and Height say. You do not need to set them.

![A 1000x700 storefront and the edit adding a red bicycle, made at 992x672 and returned at 1000x700](media/edit-own-size.jpg)

*A 1000x700 picture is edited at 992x672 and comes back at 1000x700; the infotext says `Ideogram edit size: 992x672 (picture 1000x700)`.*

Pictures up to 4096x4096 pixels are edited at their size. Turn **[Ideogram 4.6] Edit at the picture's own size** off to use Width and Height instead.

## Writing edit instructions

- **Say the change and what stays**: "Add a red bicycle leaning against the wall next to the door. Keep everything else the same."
- **For text, quote the old and the new words**: `Replace the words "THE READING NOOK" on the sign with "OPEN LATE".` "Change the sign text to OPEN LATE" may keep part of the old text
- **One change per edit** works best; chain edits for more ([below](#editing-several-times))
- **Magic Prompt writes the instruction for you**: write a short request in img2img and click ✨ - it looks at the picture and writes a full instruction caption ([Magic Prompt](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Magic-Prompt#edits))

## Editing several times

Send the result back to img2img (**Send to img2img** under the picture) and write the next change. Snapback keeps everything you did not touch from drifting, edit after edit.

## Any seed works

A picture grows from random noise, and the seed and the size decide that noise. Before version 0.3.0, an edit with the seed and size that had made its picture started from the very noise the picture had grown from: the model drew the same picture again, and the edit was ignored, whole or in part.

![A couple running in a rainy street at night; the edit to snow before version 0.3.0, unchanged; and the edit now, with snow on the street](media/edit-same-seed.jpg)

*"Turn the rainy night into a snowy winter morning with snow on the street and on the umbrella, keep the couple and the signs", with the seed that made the picture: the picture, the edit before version 0.3.0, and the edit now.*

The extension now shuffles the starting noise of every edit, in an order that follows from the reference pictures. The same seed, settings and pictures still give the same edit; it does not match the one an older version made with that seed. Pictures made from text do not change.

## Combining pictures

Several pictures at once - "the watch from image 1 on the dunes of image 2" - go through ImageStitch: see [Reference Pictures](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Reference-Pictures).

## Plain img2img

Turn **[Ideogram 4.6] Enable Reference** off, or use Ideogram 4, and img2img works as for other models: the picture is noised by the Denoising strength and redrawn from the prompt.
