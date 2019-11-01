The program can preserve the color in the image.

Consider the following example:

<p align="center"><img src="https://raw.githubusercontent.com/kelvindecosta/image-to-text-art/master/assets/docs/color/example.jpg" width="300"></p>

## Arguments

#### `color`

With the `-c` flag, the program preserves the colors in the image and applies them onto the text art.

```
  -c, --color           keep color
```

```
img2txt art ascii assets/docs/color/example.jpg -H -c
```

<p align="center"><img src="https://raw.githubusercontent.com/kelvindecosta/image-to-text-art/master/assets/docs/color/ascii.png" width="300"></p>

```
img2txt art braille assets/docs/color/example.jpg -H -c
```

<p align="center"><img src="https://raw.githubusercontent.com/kelvindecosta/image-to-text-art/master/assets/docs/color/braille.png" width="300"></p>

The color is preserved regardless of the type of output chosen ([`output_type`](./Output))

The program currently supports:

*   [ANSI escape codes](https://en.wikipedia.org/wiki/ANSI_escape_code)
*   [HTML](https://en.wikipedia.org/wiki/HTML)