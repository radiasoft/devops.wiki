# Formatting your code with pykern.pkcli.fmt

To format our python code we use the [Black](https://black.readthedocs.io/en/stable/) formatter through our own command line interface; pkcli.fmt

```bash
pykern fmt run <pathname>
```

The above example will format the singular `.py` file that pathname points at, or if `pathname` is a directory it will format all `.py` files recursively

```bash
pykern fmt diff <pathname>
```

`diff` will show you the diff between the file/dir in question if there is any


```bash
pykern fmt check <pathname> 
```
`check` will trigger an exception if there is diff

