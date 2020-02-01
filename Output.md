The program allows for controlled output.

## Arguments

#### `output-type`

The `-o` argument determines the text format

```
  -o {ansi,html}, --output-type {ansi,html}
                        type of output
```

The program currently supports:

*   [ANSI escape codes](https://en.wikipedia.org/wiki/ANSI_escape_code)
*   [HTML](https://en.wikipedia.org/wiki/HTML)

#### `output-file`

With the `-f` argument, the program writes the text into the specified file

```
  -f OUTPUT_FILE, --output-file OUTPUT_FILE
                        path to output file
```

>   Although most shells allow redirection into files this implemention is necessary.
>   This is because of the implementation that allows the text to be set to the terminal dimensions.

#### `quiet`

With the `-q` argument, the program does not write to the standard output

```
  -q, --quiet           disable console output
```