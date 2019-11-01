# `ascii`

Consider the following example:

<p align="center"><img src="https://raw.githubusercontent.com/kelvindecosta/image-to-text-art/master/assets/docs/ascii/example.png" width="300"></p>

With `ascii` subcommand of the `art` subcommand, the program converts the image to text art using [ASCII](https://en.wikipedia.org/wiki/ASCII) encoded characters.

```bash
img2txt art ascii assets/docs/ascii/example.png -H -c
```

<p align="center"><img src="https://raw.githubusercontent.com/kelvindecosta/image-to-text-art/master/assets/docs/ascii/color.png" width="300"></p>

## Arguments

#### `charset`

With the `-s` argument, the program chooses one of the `charsets` found in the [configuration file](./Config).

```
s {0,1}, --charset {0,1}
                        choice of charset (options available in config)
```

```bash
img2txt art ascii assets/docs/ascii/example.png -H
```

<p align="center"><img src="https://raw.githubusercontent.com/kelvindecosta/image-to-text-art/master/assets/docs/ascii/charset0.png" width="300"></p>

```bash
img2txt art ascii assets/docs/ascii/example.png -H -s 1
```

<p align="center"><img src="https://raw.githubusercontent.com/kelvindecosta/image-to-text-art/master/assets/docs/ascii/charset1.png" width="300"></p>

#### `negative`

With the `-n` argument, the program converts the [negative](https://en.wikipedia.org/wiki/Negative_(photography)) of the image to text art.

```
  -n, --negative        reverse grayscale
```

```bash
img2txt art ascii assets/docs/ascii/example.png -H -n
```

<p align="center"><img src="https://raw.githubusercontent.com/kelvindecosta/image-to-text-art/master/assets/docs/ascii/negative.png" width="300"></p>
