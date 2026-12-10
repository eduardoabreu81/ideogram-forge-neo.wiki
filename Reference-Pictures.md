# Reference Pictures

Ideogram 4.6 can take several pictures at once and combine them as the prompt says: an object from one into the scene of another, a person in the style of another picture, the layout of one with the colours of another. The pictures go in through Forge's built-in **ImageStitch**.

![Three combinations: a wristwatch placed on the sand of a dune landscape, a woman from a street photo drawn in the style of a comic strip, and a woman from a close-up portrait standing on the dunes in a white linen dress](media/references.jpg)

*Ideogram 4.6, 12 steps, seed 4. The prompt calls the pictures "image 1" and "image 2" in the order they were added. The person keeps her face from one picture to the other.*

## How to combine pictures

1. Select an **Ideogram 4.6** checkpoint
2. In **txt2img**, open **ImageStitch Integrated**, enable it and add the pictures. In **img2img** the img2img picture is "image 1" and ImageStitch's pictures follow
3. Write the prompt with "image 1", "image 2", ...: `The wristwatch from image 1 lying on the white sand of the dunes from image 2, at sunset.`
4. Set Width and Height for the new picture, and Generate

## Sizes and limits

- Each picture keeps **its own size** on the model's 32-pixel grid, up to 4096x4096 pixels, as Ideogram's pipeline does. Turn **[Ideogram 4.6] ImageStitch pictures at their own size** off to use Forge's **Maximum Side Length for Reference Images** instead
- All pictures together take at most **20480 tokens** (one per 32x32 pixels: about 21 megapixels). Pictures past that are left out, and the console says how many were used
- Each extra picture adds work: a 1344x768 picture with two 1-megapixel references took 21-29 seconds on an A40, against 12 seconds without references

## Writing the prompt

- **Name each picture's part**: "the wristwatch from image 1", "the dunes from image 2"
- **Say how they come together**: which one is the subject, where it goes, how large, in which light
- **Frame it**: "a close-up product photograph", "one comic panel filling the whole picture". Without it the model may keep image 2's framing and put the subject in small
- **Magic Prompt** in img2img looks at all the pictures and writes the instruction for you ([Magic Prompt](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Magic-Prompt#edits))

## Editing one picture

With a single picture in img2img at Denoising strength 1, Ideogram 4.6 **edits** it instead: see [Editing](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Editing).
