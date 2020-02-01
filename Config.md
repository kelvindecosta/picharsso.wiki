# `config`

In its current state, with the `config` subcommand, the program simply outputs the _absolute path_ of the configuration file

```bash
picharsso config
```

```
/path/to/site-packages/image_to_text_art/config.json
```

The contents of the configuration file should look similar to this:

```json
{
    "charsets" : [
        " :!?PG@",
        " .,:;irsXA253hMHGS#9b&@"
    ],
    "charset" : 0,
    "output_type" : "ansi",
    "threshold" : 128
}
```

## Fields

*   [`charsets` & `charset`](./ASCII#charset)
*   [`output_type`](./Output#output-type)
*   [`threshold`](./Braille#threshold)
