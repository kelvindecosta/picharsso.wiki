When converting images to their corresponding text art forms, it is necessary to resize them.

This allows for control on the number of characters of the text art form.

## Arguments

#### `height` & `width`

The program takes two arguments, `-H` & `-W` that determine the size of the output text art form.

```
  -W [width], --width [width]
                        width of output in characters, flags to fit terminal
  -H [height], --height [height]
                        height of output in characters, flags to fit terminal
```

Each of the two arguments can have values belonging to three *working* cases:

*   **`None`**

    This case occurs when the argument is used as a flag.
    The program sets the dimension of the text art to that of the terminal.

    In other words:
    *   `-H` sets the text art `height` to the `height` of the terminal in characters.
    *   `-W` sets the text art `width` to the `width` of the terminal in characters.

*   **`N`** where `N > 0`

    This case occurs when the argument has a positive integer as its value.
    The program sets the dimension of the text art to the specified value

    In other words:
    *   `-H 40` sets the text art `height` to `40` characters.
    *   `-W 80` sets the text art `width` to `80` characters.

*   **`0` or `False`**:
    
    This case occurs when the argument has `0` as its values or if it is not used at all.

    If _both_ the `height` & the `width` are not set, the program sets the text art dimensions to that of the terminal.

    If _only one_ of them is not set, the program calculates that dimensions based on the other while _preserving the aspect ratio_ of the image.

>   In its current state the program throws an error if either `-H` or `-W` takes a non positive integer as a value

## Usage

Consider the following example:

<p align="center"><img src="https://raw.githubusercontent.com/kelvindecosta/image-to-text-art/master/assets/docs/size/example.jpg" width="300"></p>

The following table shows some use cases & how to achieve them.

|Case  | Arguments   | Description                                                     | Preserves Ascpect Ratio | Screenshot   |
|:----:|-------------|-----------------------------------------------------------------|:-----------------------:|:------------:|
|**1** |-            |Sets both dimensions to those of terminal                        |:x:                      |<img src="https://raw.githubusercontent.com/kelvindecosta/image-to-text-art/master/assets/docs/size/case01.png" width="300">|
|**2** |`-H`         |Sets `height` to terminal `height`                               |:heavy_check_mark:       |<img src="https://raw.githubusercontent.com/kelvindecosta/image-to-text-art/master/assets/docs/size/case02.png" width="300">|
|**3** |`-W`         |Sets `width` to terminal `width`                                 |:heavy_check_mark:       |<img src="https://raw.githubusercontent.com/kelvindecosta/image-to-text-art/master/assets/docs/size/case03.png" width="300">|
|**4** |`-H -W`      |Equivalent to **1**                                              |:x:                      |<img src="https://raw.githubusercontent.com/kelvindecosta/image-to-text-art/master/assets/docs/size/case01.png" width="300">|
|**5** |`-H -W 0`    |Equivalent to **2**                                              |:heavy_check_mark:       |<img src="https://raw.githubusercontent.com/kelvindecosta/image-to-text-art/master/assets/docs/size/case02.png" width="300">|
|**6** |`-W -H 0`    |Equivalent to **3**                                              |:heavy_check_mark:       |<img src="https://raw.githubusercontent.com/kelvindecosta/image-to-text-art/master/assets/docs/size/case03.png" width="300">|
|**7** |`-H 20`      |Sets `height` to `20` characters                                 |:heavy_check_mark:       |<img src="https://raw.githubusercontent.com/kelvindecosta/image-to-text-art/master/assets/docs/size/case07.png" width="300">|
|**8** |`-W 40`      |Sets `width` to `40` characters                                  |:heavy_check_mark:       |<img src="https://raw.githubusercontent.com/kelvindecosta/image-to-text-art/master/assets/docs/size/case08.png" width="300">|
|**9** |`-H 20 -W`   |Sets `height` to `20` characters & `width` to terminal `width`   |:x:                      |<img src="https://raw.githubusercontent.com/kelvindecosta/image-to-text-art/master/assets/docs/size/case09.png" width="300">|
|**10**|`-W 40 -H`   |Sets `width` to `40` characters & `height` to terminal `height`  |:x:                      |<img src="https://raw.githubusercontent.com/kelvindecosta/image-to-text-art/master/assets/docs/size/case10.png" width="300">|
|**11**|`-H 20 -W 40`|Sets `height` to `20` characters & `width` to `40` characters    |:x:                      |<img src="https://raw.githubusercontent.com/kelvindecosta/image-to-text-art/master/assets/docs/size/case11.png" width="300">|

>   When preserving the aspect ratio, the program seems to set one dimension as _dominating_
>
>   Usually, to fit the text in one screen, you should assign the larger dimension as the _dominating_ one.
>   For instance, to fit a `1920x1080` image in one screen of the terminal, try `-W`