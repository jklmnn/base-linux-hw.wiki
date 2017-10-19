1. Build a compressed kernel image with `make bzImage` from the kernel source.
2. To boot this image with grub2, the `linux` grub module is required.
3. To boot the bare kernel use the grub2 commands `linux /path/to/bzImage` and `boot`. Since there is nothing the kernel could use as init, it will panic.