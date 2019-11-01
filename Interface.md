The command `img2txt` is the entry point of the program.

```bash
img2txt
```

```
usage: img2txt [-h] {config,art} ...

Image to Text Art

positional arguments:
  {config,art}
    config      show config path
    art         transform image to text art

optional arguments:
  -h, --help    show this help message & exit
```

## Subcommands

There are two subcommands:

* [`config`](./Config)
* [`art`](./Art)