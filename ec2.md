`abcli` encourages creating AMIs and launching them through `abcli instance from_image`. These instances will boot up with `abcli` already installed. Alternatively, the user can launch an instance using `abcli instance from_template` or through the aws web interface. Either way, take note of the four digits in the Public DNS (IPv4).

Open a terminal and run,

```
abcli ssh ec2 <ipv4-address>
```

Now, paste the contents of the clipboard into the terminal and wait for completion.
