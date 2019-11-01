# `braille`

Consider the following example:

<p align="center"><img src="https://raw.githubusercontent.com/kelvindecosta/image-to-text-art/master/assets/docs/braille/example.jpg" width="300"></p>

With `braille` subcommand of the `art` subcommand, the program converts the image to text art using [Braille](https://www.unicode.org/charts/PDF/U2800.pdf) encoded characters.

## Arguments

#### `threshold`

With the `-t` argument, the program specifies the minimum pixel intensity for each pixel to be counted in the Braille pattern.

```
  -t threshold, --threshold threshold
                        threshold pixel intensity
```

```bash
img2txt art braille assets/docs/braille/example.jpg -H
```

<p align="center"><img src="https://raw.githubusercontent.com/kelvindecosta/image-to-text-art/master/assets/docs/braille/threshold128.png" width="300"></p>

```bash
img2txt art braille assets/docs/braille/example.jpg -H -t 64
```

<p align="center"><img src="https://raw.githubusercontent.com/kelvindecosta/image-to-text-art/master/assets/docs/braille/threshold64.png" width="300"></p>
