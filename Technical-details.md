# Technical details

## Hardware Specifications of Emulated hardware:

* 32-Bit OR1000 Emulator with MMU, TICK counter and PIC ([OR1K Specification][or1k specification])
* 32 MB Ram
* UART 16550
* ocfb Framebuffer 320x240 32bpp
* ATA connected to a hard drive
* Linux Terminal Emulator
* 5 MB image running Linux 3.1 and busybox 1.19 (and much more)
    
### Memory Map:

    0x00000000 - 0x02000000    32 MB Random Access Memory
    0x90000000 - 0x90000006    UART 16550 connected to the terminal and keyboard
    0x91000000 - 0x91001000    opencore VGA/LCD 2.0 core frame buffer (320x200 32bpp)
    0x92000000 - 0x92001000    Ethernet MAC controller (not working, just for compatibility)
    0x9e000000 - 0x9e001000    ATA controller simulating a 8MB empty hard disk

## Compatibility
Currently the program is tested under following browsers
 * Firefox 17
 * Opera 12
 * Google Chrome 23 (if running locally you have to run the browser with the command --disable-web-security)
 * Safari under iOS: works but no keyboard input
 * Safari 5: no framebuffer
 * Internet Explorer 10: no framebuffer (fun fact: it has the best simulation speed of all browsers)


## Javascript Optimizations

### Big vs. Little Endian
The machine is big endian machine, but the typed array from Javascript work with little endian. Most of the memory accesses are 32 Bit. So at the beginning, after loading the image every 32-Bit word is swapped and 8 and 16 Bit memory accesses are treated in a special way.

### Transform between unsigned and signed integers
Javascript normally does have predefined types. To cast to unsigned and signed values one can use the `(number >>> 0)` and `(number >> 0)` modifier, which does only change the type of "number".

### Speed of unsigned vs. signed variables
In Javascript every number is supposed to be a double precision floating point number. However the Javascript compiler optimize the code and try to figure out if an integer is also appropriate. Unfortunately the support of fast unsigned integers is still missing in all compilers. So they are transformed into doubles. The code is optimized to prevent as much unsigned int arithmetic as possible.

### Sign extend
Sometimes a few number must be sign extended. This is done efficiently by the command `(number << x) >> x`, where x is an appropriate shift value. To sign extend an 8 bit value to a 32 bit value the command is `((number << 24) >> 24)`.

### Neglecting Flags
The Carry Flag and Overflow Flag are not used by the gcc compiler. So they are mostly ignored in this emulation. The code to support these flags can be uncommented for better compatibility but lowered speed.

### Instruction MMU
Most of the time the whole instruction fetch is done very efficiently with the command

    if (!((oldpc^this.pc) & 0xFFFFE000)) {
        oldpc = this.pc;
        ins = uint32mem[(this.instlb^oldpc) >>> 2];
    } else
    ...

The important trick is first to check if the current page is still valid and if this is the case just to xor the program counter. This can fail if the tlb of this page is changed while being on the same page.

### Hardware TLB Refill Hack
The TLB Refill is done in Javascript. Unfortunately this makes it dependent on the Linux kernel as it needs the pointer to the internal translation table of 
the Linux kernel.

[or1k specification]: http://opencores.org/or1k/Main_Page