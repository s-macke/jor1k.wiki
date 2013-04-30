1. The easiest way to build the image is by using [this Ubuntu VirtualBox image](http://opencores.org/or1k/Ubuntu_VirtualBox-image_updates_and_information).
1. In `$HOME/soc-design/linux/` you can type `make` and it will build the kernel together with an initramfs containing busybox.
   * The initramfs is located in `arch/openrisc/support/initramfs`, relative to the Linux folder.
1. After building, there will be two files in the `linux` folder:
   * `vmlinux`. This image is usable in `or1ksim` using `sim -f arch/openrisc/or1ksim.cfg vmlinux`.
   * `vmlinux.bin`: `jor1k` needs this image.


