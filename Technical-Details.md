# Technical Details

How the extension runs Ideogram inside Forge Neo. You do not need any of this to use it.

## The model

- **One DiT for both versions**: 34 single-stream blocks, 9.3B parameters, hidden size 4608 (18 heads of 256), SwiGLU feed-forward, RMS norms before and after attention and feed-forward ("sandwich" norms), adaLN modulation with a tanh gate, a final LayerNorm. Ideogram 4.6 adds a projection for reference latents and an indicator embedding for them
- **Positions**: 3-axis rotary embeddings (MRoPE, interleaved, sections 24/20/20, theta 5,000,000). Text tokens sit at (i, i, i); picture tokens at (0, h, w) offset by 65536; each reference picture starts after the previous one
- **Version detection**: from the tensors in the file (the reference projection), not from its name
- **Ported from Ideogram's inference code** (Apache-2.0) and checked against it on CPU, number for number, for both versions, with and without references, in float32 and float16

## Text encoder

- **Qwen3-VL 8B**, Forge's own loader. Ideogram reads 13 hidden layers (1, 4, 7, ..., 34 and 36) and concatenates them: 13 x 4096 features per token
- Forge's Qwen3-VL applies the final norm before its last layer's output; Ideogram reads it without that norm, so the extension removes the norm while it encodes (ComfyUI builds it the same way)
- The prompt goes through Ideogram's chat template; with reference pictures, the last three tokens of the assistant header are dropped, as Ideogram does

## Latents

- The stock FLUX.2 autoencoder (`flux2-vae`); Ideogram normalizes its latents with its own per-channel shift and scale tables instead of the autoencoder's batch-norm statistics
- Reference pictures are encoded to the posterior **mean**, as Ideogram does, and packed as 2x2 patches of the 128-channel latent (512 features per token)

## Schedules

Logit-normal flow schedules whose mean follows the picture's size: `mean = mu + alpha * ln(pixels / 512²)`.

| Schedule | mu | std | alpha | Steps | CFG |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Ideogram 4 Default | 0 | 1.75 | 0.5 | 20 | 7 |
| Ideogram 4 Turbo | 0.5 | 1.75 | 0.5 | 12 | 7 |
| Ideogram 4 Quality | 0 | 1.5 | 0.5 | 48 | 7 |
| Ideogram 4.6 | 1.25 | 2.25 | 0.25 | 12 | 1 |

Other schedule types run on Forge's flow schedule with a shift that follows the same size rule.

## Ideogram 4's guidance

`v = w * v_cond + (1 - w) * v_uncond`, with `v_uncond` from a second model on the picture's tokens alone (no text). `w` is the CFG for the main steps and 3 for the last `ceil(steps / 16)` "polish" steps. In Forge, the negative pass of each batch is routed to that image-only pass; the polish value is given through Forge's conditioning modifiers. The unconditional model is loaded as a second Forge model and handed to Forge's memory management for the sampling, so it is offloaded like any other model. ostris' LoRA is applied as forward hooks during that pass only.

The prompt's LoRAs are added to the unconditional model as forward hooks too (regional ones weighted by their boxes over the picture's tokens), so the guidance does not multiply their effect.

## Editing

- The edited picture is the first reference; the output starts from noise at the picture's own size on the 32-pixel grid
- All references together take at most 20480 tokens (one per 32x32 pixels); each at most 4096x4096 pixels
- **Snapback** (Ideogram's `diff_snapback`): the difference between edit and original is blurred, thresholded and feathered into a mask; outside it the original pixels come back, and inside the edit's colours are shifted to match the original's at the mask's edge

## float16 (RTX 20 and older)

Cards without bf16 compute in float16. The residual stream stays in float32; the value projection and one SwiGLU input run scaled by 2^-8 and are scaled back in float32 just before the norms that undo any scale, so nothing overflows and the result is the bf16 one up to rounding.

## Regional LoRA

A LoRA tagged inside an element is loaded as low-rank pairs; forward hooks on each layer it touches subtract `(1 - w) * delta` where `w` is 1 on the element's box (picture tokens) and words (text tokens) and 0 elsewhere. The layer chooses its part of the sequence by its place: the text projection sees the text, the reference projection the references, the input and final layers the picture, the blocks the whole sequence.

## Magic Prompt

Ideogram's official prompts, on Forge's own Qwen3-VL layers with a key-value cache and the Magic Prompt LoRA as forward hooks (rank 128, attention and MLP of the language model, and the vision tower). Text-to-image runs two prompts: a brief, then the caption for the aspect ratio; edits run one prompt with the pictures through the vision tower. Generation runs in bfloat16 where the card has it: Forge runs the text encoder in float32, which is right for one encoding pass but would cast every weight again for each generated token.

When the text encoder doesn't fit, Forge loads its biggest modules first and keeps the rest in RAM, copied over for every token. The biggest is `embed_tokens` (1.19 GB in bf16), which generation reads one row of per token. So while Magic Prompt writes, the text encoder is unloaded and loaded again with `embed_tokens` replaced by a module without parameters that looks the rows up in RAM, and, without pictures, with the vision tower (0.59 GB) out of sight; at the end it is unloaded again and both are put back. A LoRA Forge merges into either of them, or a quantized table, keeps the usual load. The LoRA's weights on the GPU are dropped when the block ends.

## What the extension changes in Forge

Nothing on disk. At start-up it adds, in memory: the Ideogram model class to Forge's loader, the schedule types, the `Ideogram` preset (`ideogram` on an older Forge Neo), the settings, the accordion, the API route, and hooks around prompt processing (for JSON captions' `#` colours) and sampling (for the guidance and the edit size). With another Ideogram extension installed, or an incompatible Forge, it adds nothing.
