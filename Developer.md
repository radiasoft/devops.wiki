# Formatting your code with pykern.pkcli.format
[Source](https://github.com/radiasoft/pykern/blob/master/pykern/pkcli/fmt.py) in `pykern.pkcli.fmt`

To format our python code we use the [Black](https://black.readthedocs.io/en/stable/) formatter through our own command line interface; `pykern.pkcli.fmt`

### Running the formatter

```bash
pykern fmt run <pathname>
```

The above example will format the singular `.py` file that `pathname` contains, or if `pathname` is a directory it will format all `.py` files recursively

### Getting and checking the diff
```bash
pykern fmt diff <pathname>
```

`diff` will show you the diff between the file/dir in `pathname` and a formatted version of that file/dir, if there is any


```bash
pykern fmt check <pathname> 
```
`check` will trigger an exception if there is diff

# Continuous integration with pykern.pkcli.continuousIntegration
[Source](https://github.com/radiasoft/pykern/blob/master/pykern/pkcli/ci.py) in `pykern.pkcli.ci`

### Checking for prints
```bash
pykern ci check_prints
```

The above example recursively checks repo for (naked) print and pkdp calls


### Running continuous integrations checks and tests
```bash
pykern ci run
```

The above example runs continuous integration checks and tests. It calls `check_prints`, checks the formatting, and then runs `pykern.pkcli.test.default_command`
