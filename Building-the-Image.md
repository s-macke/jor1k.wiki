1. The easiest way to build the image is by using [this Ubuntu VirtualBox image](http://opencores.org/or1k/Ubuntu_VirtualBox-image_updates_and_information).
1. In `$HOME/soc-design/linux/` you can type `make` and it will build the kernel together with an initramfs containing busybox.
   * The initramfs is located in `arch/openrisc/support/initramfs`, relative to the Linux folder.
1. After building, there will be two files in the `linux` folder:
   * `vmlinux`. This image is usable in `or1ksim` using `sim -f arch/openrisc/or1ksim.cfg vmlinux`.
   * `vmlinux.bin`: `jor1k` needs this image.
1. Steps to build the image with framebuffer support:
   * Add Framebuffer support in the Linux .config file. Type `make menuconfig` and activate  
   Device Drivers -> Graphics Support -> Support for frame buffer devices  
   Device Drivers -> Graphics Support -> OpenCores VGA/LCD core 2.0 framebuffer support  
   * Change the file 'ordb2a.dts' in arch/openrisc/support/boot/dts/ 
   Substitute the 'bootargs' line to  
   `bootargs = "console=uart,mmio,0x90000000,115200 video=ocfb:mode_option=320x240-32";`  
   and add  
   `fb0: fb@91000000 {  `  
   `		compatible = "opencores,ocfb";  `  
   `		reg = <0x91000000 0x400000>;  `  
   `		interrupts = <8>;  `  
   `	};  `  

1. Some programs contributed to the demo site image are part of the [ncurses](http://www.gnu.org/software/ncurses/) package
  



