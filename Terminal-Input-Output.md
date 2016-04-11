## Terminal Input/Output
This page aims to provide a detailed overview of how typed characters are received, processed, and displayed on the terminal.

For other details of how jor1k works, check out the [Technical details Wiki page](https://github.com/s-macke/jor1k/wiki/Technical-details).

### Overview
Jor1k currently supports the following input devices:

1. A "terminal input" device, which sends and receives data through UART
2. An Opencores [keyboard device](https://github.com/s-macke/jor1k/blob/master/js/worker/dev/keyboard.js)
3. A Virtio [input device](https://github.com/s-macke/jor1k/blob/master/js/worker/dev/virtio/input.js)

### Character Input and Printing Using the Terminal Input Device
The goal of the detailed description below is to better understand and document this process so that [issue #26](https://github.com/s-macke/jor1k/issues/26) can be addressed effectively.

##### Initialization
1. Jor1k master registers handlers for DOM input events ([(master) system.js#L140](https://github.com/s-macke/jor1k/blob/master/js/master/system.js#L140))
1. Terminal-Linux registers handler for `tty0/tty1` message from worker ([(master) terminal-linux.js#L9](https://github.com/s-macke/jor1k/blob/master/js/plugins/terminal-linux.js#L9))
1. Worker initializes the UART devices for each of the two TTYs and assigns them interrupt vectors ([(worker) system.js#L140](https://github.com/s-macke/jor1k/blob/master/js/worker/system.js#L140))
1. The UART devices register handlers for `tty0/tty1` messages from master ([(worker) uart.js#L79](https://github.com/s-macke/jor1k/blob/master/js/worker/dev/uart.js#L79))

##### Runtime
1. On keyboard input, the master checks if a terminal was focused earlier ([(master) system.js#L141](https://github.com/s-macke/jor1k/blob/master/js/master/system.js#L141))
1. Master calls TerminalInput's `OnKeyPress/OnKeyDown/OnKeyUp` method ([(master) system.js#L143](https://github.com/s-macke/jor1k/blob/master/js/master/system.js#L143))
1. TerminalInput transforms keys and calls master's `SendChars` method ([(master) terminal-input.js#L34](https://github.com/s-macke/jor1k/blob/master/js/master/dev/terminal-input.js#L34))
1. `SendChars` sends the `tty0/tty1` message to worker with data ([(master) system.js#L252](https://github.com/s-macke/jor1k/blob/master/js/master/system.js#L252))
1. UART receives the characters and pushes them into its receive buffer ([(worker) uart.js#L118](https://github.com/s-macke/jor1k/blob/master/js/worker/dev/uart.js#L118))
1. UART raises interrupt (`UART_IIR_CTI`, signifying a character timeout) ([(worker) uart.js#L123](https://github.com/s-macke/jor1k/blob/master/js/worker/dev/uart.js#L123))
1. CPU handles interrupt ([(worker) system.js#L223](https://github.com/s-macke/jor1k/blob/master/js/worker/system.js#L223))
1. ... CPU, OS stuff ...
1. CPU writes to UART register using memory-mapped I/O ([(worker) ram.js#L166](https://github.com/s-macke/jor1k/blob/master/js/worker/ram.js#L166))
1. UART adds characters to transmit buffer ([(worker) uart.js#L247](https://github.com/s-macke/jor1k/blob/master/js/worker/dev/uart.js#L247))
1. UART raises interrupt (`UART_IIR_THRI`, signifying that the transmitter holding register is empty, because the transmitter buffer is immediately emptied) ([(worker) uart.js#L251](https://github.com/s-macke/jor1k/blob/master/js/worker/dev/uart.js#L251))
1. UART empties the transmission buffer and sends its data with the `tty0/tty1` message to master ([(worker) uart.js#L111](https://github.com/s-macke/jor1k/blob/master/js/worker/dev/uart.js#L111))
1. Terminal-Linux calls Terminal's `PutChar` method ([(master) terminal-linux.js#L11](https://github.com/s-macke/jor1k/blob/master/js/plugins/terminal-linux.js#L11))
1. `PutChar` transforms and "prints" the message data to the DOM ([(master) terminal.js#L736](https://github.com/s-macke/jor1k/blob/master/js/master/dev/terminal.js#L736))
1. Terminal-Linux calls the optional `onCharReceived` callback function supplied by client code ([(master) terminal.js#L835](https://github.com/s-macke/jor1k/blob/master/js/master/dev/terminal.js#L835))

