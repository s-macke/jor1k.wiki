**Currently the whole toolchain is changed to musl instead of uclibc. Therefore, the sysroot environment is not up to date.**

## Chroot into a sysroot environment ##
---
The easiest way to develop for jor1k is to use the provided sysroot-environment and using the qemu-user tools. The kernel must support the binfmt-feature and the Linux distribution should run on the x86-64 architecture.

1. Download sysroot environment (83MB)

  `wget www.simulationcorner.net/jor1k-sysroot.tar.xz`

2. Extract the compressed sysroot

  ```
  tar -xvJf jor1k-sysroot.tar.xz
  cd jor1k-sysroot
  ```

3. copy qemu-or1k-static to sysroot/usr/bin

  `cp qemu-or1k-static sysroot/usr/bin`

4. install the binfmt packages on your system and provide the kernel the or1k binary header details.

  `mount binfmt_misc -t binfmt_misc /proc/sys/fs/binfmt_misc`

  `echo ":qemu-or1k:M:0:\x7fELF\x01\x02\x01\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x02\x00\x5c:\xff\xff\xff\xff\xff\xff\xff\xff\xff\xff\xff\xff\xff\xff\xff\xff\xff\xfe\xff\xff:/usr/bin/qemu-or1k-static:OC" > /proc/sys/fs/binfmt_misc/register`

  If you use Debian, try the following

  ```
  sudo apt-get install binfmt-support
  sudo cp binfmt-qemu-or1k /var/lib/binfmts/qemu-or1k
  sudo /etc/init.d/binfmt-support restart
  ```

5. Enter the chroot environment 

  `sudo chroot sysroot /usr/bin/qemu-or1k-static -E PATH=/bin:/sbin:/usr/bin:/usr/sbin:/usr/local/bin bin/sh`

6. To improve the compatibility execute the following commands before step 5
    ```
    cp /etc/resolv.conf sysroot/etc/
    mount -t proc none sysroot/proc
    mount -t sysfs none sysroot/sys
    mount -o bind /dev sysroot/dev
    mount -o bind /dev/pts sysroot/dev/pts
    ```
---


## The complex way ##
---
Take a look at https://github.com/s-macke/jor1k-toolchain-builder

For further information about the toolchain: http://opencores.org/or1k/Main_Page





