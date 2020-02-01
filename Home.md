Welcome to the `picharsso` wiki

## Overview

A command line utility to convert an image to text art

## Installation

```bash
pip install picharsso
```

## Example

Consider the following poster:

<p align="center"><img src="https://raw.githubusercontent.com/kelvindecosta/picharsso/master/assets/readme/example.jpg" width="300"></p>

The following images are screenshots of the outputs of different runs on a terminal with a dark background.

### ASCII

#### Grayscale

```bash
picharsso art ascii assets/readme/example.jpg -H
```

<p align="center"><img src="https://raw.githubusercontent.com/kelvindecosta/picharsso/master/assets/readme/ascii-gray.png" width="300"></p>

#### Color

```bash
picharsso art ascii assets/readme/example.jpg -H -c
```

<p align="center"><img src="https://raw.githubusercontent.com/kelvindecosta/picharsso/master/assets/readme/ascii-color.png" width="300"></p>

### Braille

#### Grayscale

```bash
picharsso art braille assets/readme/example.jpg -H
```

<p align="center"><img src="https://raw.githubusercontent.com/kelvindecosta/picharsso/master/assets/readme/braille-gray.png" width="300"></p>

#### Color

```bash
picharsso art braille assets/readme/example.jpg -H -c
```

<p align="center"><img src="https://raw.githubusercontent.com/kelvindecosta/picharsso/master/assets/readme/braille-color.png" width="300"></p>
