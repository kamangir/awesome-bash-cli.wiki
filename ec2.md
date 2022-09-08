`abcli` encourages [creating one or more AMIs](creating-an-AMI) and launching them through `abcli instance from_image`. These instances will boot up with `abcli` already installed. Alternatively, the user can launch an instance using `abcli instance from_template` or through the [aws web interface](https://aws.amazon.com/). Either way, take note of the four digits in the Public DNS (IPv4), then open a terminal and type in,

```bash
abcli ssh ec2 <ipv4-address>
```

Wait for the machine to boot, then paste the [contents of the clipboard](seed) in the terminal and wait for completion.
