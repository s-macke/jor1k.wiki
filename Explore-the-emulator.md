First wait until the operating system finished booting. Then press `enter`.

## Get information about the system

To know what you are running, type the following command:

    # uname -a

More detailed information can be retrieved from the `/proc` filesystem.

    # cat /proc/cpuinfo

shows the details about the cpu.

    # top

shows all running processes. Stop this program by pressing `q`.


## Fun with the framebuffer

First try to find out the details about the framebuffer by the software `fbset`. There is a graphic demo demo available called `fbdemo`. Close the program by pressing `CTRL+c`. You can fill the buffer manually with random data by executing

    # dd if=/dev/urandom of=/dev/fb0

There are some demos available  from the directfb package. Try

  * `df_neo`
  * `df_andi`
  * `df_texture`
  * `df_matrix`
  * `df_knuckles`
  * `df_window`  (you should check the touchscreen support)
  * `df_dok`  (This is some sort of benchmark but. Don't trust the result as the timer is no synchronized 
with a real clock.)

Close the programs by pressing `CTRL+c`

The Framebuffer comes with a touchscreen. It it already calibrated. Try `ts_test`.

## Terminal Demos

Enter `worm`, `rain`, `xmas` or `firework`
Close the programs by pressing `CTRL+c`

## Play games

Some games are available. Try

  * `hanoi`
  * `bs`
  * `knight`

Close the program by pressing `CTRL+c`

## Use the arbitrary precision calculator

By executing `bc -l` you can open a calculator.

    2^1000     # to calculate a big power or
    4*a(1)     # to calculate Pi.

## Play Monkey Island

Yes, by accessing the demo website you have downloaded the LucasArts adventure Monkey Island. But don't worry it is just the demo.
You can run it by using the command `scummvm` and then pressing start.
Unfortunately the demo is very slow. You have to wait a while until you can play. The speed of this game depends on your browser and your CPU processing power.

## Hard Disk support

The demo supports a 8MB hard drive image plugged in as an ATA device. To access it you have to build a filesystem on the device. `mkfs.ext2 /dev/sda`. Mount the drive by typing the command `mount /dev/sda /mnt`


## Destroy the system

Ever wanted to see what happens if you execute `rm -rf / `. Try it in the emulator. It's safe. Note that some built in bash commands are still working like `echo`, `pwd` or `set`.