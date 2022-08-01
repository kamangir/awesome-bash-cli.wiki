The `seed` is [a set of bash instructions](https://github.com/kamangir/awesome-bash-cli/blob/main/bash/plugins/seed.sh) that installs `abcli` on a Linux machine. The seed is delivered through either an external USB key or the clipboard.

---

To create a seed USB key:

1. Wipe a USB key, name it `SEED`, and insert it into a machine that is running `abcli`.
1. open a terminal and type in:

```
abcli seed . key
abcli seed eject
```