First wait until the operating system finished booting. Then press `enter`.

## Get information about the system

To know what you are running, type the following command:

    # uname -a

More detailed information can be retrieved from the `/proc` filesystem.

    # cat /proc/cpuinfo

shows the details about the cpu.

    # cat /proc/meminfo

shows the details about the memory.

    # top

shows all running processes. Stop this program by pressing `q`.


## Fun with the framebuffer

First try to find out the details about the framebuffer by the software `fbset`. There is a graphic demo demo available called `fbinfo`. Close the program by pressing `CTRL+c`. You can fill the buffer manually with random data by executing

    # dd if=/dev/urandom of=/dev/fb0

## Play games

Some games are available. Try

  * hanoi
  * bs
  * knight

Close the program by pressing `CTRL+c`

## Screensaver worm

Enter

    worm

and watch a few worms travelling on your screen. Close the program by pressing `CTRL+c`


## Use the arbitrary precision calculator

By executing `bc -l` you can open a calculator.

    2^1000     # to calculate a big power or
    4*a(1)     # to calculate Pi.


## Destroy the system

Ever wanted to see what happens if you execute `rm -rf / `. Try it in the emulator. It's safe. Note there are some built in bash commands still working like `echo` or `echo`, `pwd` or `set`.