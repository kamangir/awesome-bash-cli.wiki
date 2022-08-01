The `seed` is [a set of bash instructions](https://github.com/kamangir/awesome-bash-cli/blob/main/bash/plugins/seed.sh) that installs `abcli` on a Linux machine and is delivered through either an external USB key or the clipboard.

## Create a seed USB key

1. Wipe a USB key, name it `SEED`, and insert it into a machine that is running `abcli`.
1. In a terminal run:

```
abcli seed . key
abcli seed eject
```

## Deliver the seed through clipboard

Find a machine that is running `abcli` and open two terminals. In the first terminal, `ssh` to the target machine. In the second terminal run:

```
abcli seed <target-machine>
```

Now switch to the first terminal and paste the clipboard (`Ctrl+V`). Type in `abcli seed help` for details.