No doubt, writing a fast emulator for the Web Browsers is hard. You have to deal with a lot of technologies and none of them is naturally suitable for this job. That jor1k manages over 100 MIPS is an elaborate task. And jor1k is still based on ordinary machine code interpretation. 

To speed up even more you have to take a look at other emulators such as [QEMU](http://www.qemu.org/) which is probably the most advanced and versatile emulator out there. It beats jor1k by one or two orders of magnitude. 
The technique behind QEMU is called just in time (JIT) recompilation or dynamic recompilation of the machine code. It translates the machine code of one machine to another machine. To do this, it has to work on very low level and obviously, it can't run in the browser.

what do you need to use the same technology in the browser?

### 1. ✔ Produce and run new code during run time.
This can already be done in JavaScript via [eval](https://www.w3schools.com/jsref/jsref_eval.asp)
and can be done in principle in WebAssembly too by filling a bytearray.

### 2. ✔ Share memory between the modules.
All modules can share the same memory. E. g. you can give them the same array.

### 3. ✔ Link compiled code modules.
You can define an interface for the compiled code and import and export functions. However this can be very slow as the code can run through an foreign function interface.

### 4. ✔ Goto statement
While the goto statement is frowned upon, it is still quite natural on the machine language level. Neither Javascript, nor WebAssembly support this valueable feature. However, there is a trick to do the same via `switch case` and an endless loop.

```
var goto_label = 1;
while(1)  {
    switch(goto_label) {
        case 1: // label 1
            .... do something ....
            goto_label = 2;
            continue;

        case 2:  // label 2
            .... do something ....
            if (condition) goto_label = 1; else goto_label = -1;
            continue;

        case -1: // end execution
            break;
    }
}
```

### 5. ?✔? Temporary halt within functions and start from there. Trap dangerous functions.
Javascript and WebAssembly doesn't support it naturally. However, like in point 4, you can do it yourself. With `switch case`, you can build a logic, in which you can jump to stop and start at every instruction. Unfortunately, this enlarges the code significantly.

### 6. ✔ Code unloading capabilities. Garbage collection.
This is automatically done via the JavaScript engine. Just remove all links to an object.








