1. Build a compressed kernel image with `make bzImage` from the kernel source.
2. To boot this image with grub2, the `linux` grub module is required.
3. To boot the bare kernel use the grub2 commands `linux /path/to/bzImage`, `initrd /path/to/initramfs` and `boot`.  
The initramfs can be built calling `find . | cpio -o -H newc > initramfs` where find needs to point at all the required files. There must be a file called `init` at the root which is executed by the kernel and needs to start the rest of the system.