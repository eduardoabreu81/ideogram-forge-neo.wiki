# Sizes and Aspect Ratios

Both models were trained on many sizes and shapes; you do not need a special resolution list.

![The same hot air balloon prompt at 1024x1024, 768x1344, 1344x768, 1568x672 and 1536x1536](media/sizes.jpg)

*Ideogram 4.6, the same prompt and seed at five sizes: 12 seconds each at about one megapixel, 30 seconds at 1536x1536.*

<details>
<summary>Prompt</summary>

```
a hot air balloon drifting over rows of purple lavender fields at sunrise, a stone farmhouse in the distance
```

</details>

## Limits

| | Ideogram 4 | Ideogram 4.6 dev |
| :--- | :--- | :--- |
| Side | 256 to 2048 pixels | 256 pixels up to 4096 x 4096 |
| Multiple of | 16 | 16 (edits: 32, done for you) |
| Aspect ratio | up to 6:1 | up to 6:1 |

## Tips

- **About one megapixel** (1024x1024, 1344x768, 832x1216, ...) is the sweet spot for speed
- **The schedules follow the size**: Ideogram's schedule types shift with the number of pixels, so larger pictures keep their detail without changing any setting ([Guidance and Schedules](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Guidance-and-Schedules))
- **Tell the caption the shape**: Magic Prompt writes for the Width and Height you set, so set them before you click it
- **Wide and tall pictures** keep their composition: the 21:9 picture above has the same balloon, farmhouse and rows as the square one
- **Hires. fix** works; Ideogram's schedule types follow its pass too
- **Edits** keep the edited picture's size, whatever Width and Height say ([Editing](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Editing#sizes))

## Time by size

Ideogram 4.6, 12 steps, on an A40:

| Size | Pixels | Time |
| :--- | :--- | :--- |
| 1024x1024 | 1.0 MP | 12 s |
| 1344x768 / 768x1344 | 1.0 MP | 12 s |
| 1568x672 | 1.05 MP | 12 s |
| 1536x1536 | 2.4 MP | 30 s |

More in [Performance and Memory](https://github.com/eduardoabreu81/ideogram-forge-neo/wiki/Performance-and-Memory).
