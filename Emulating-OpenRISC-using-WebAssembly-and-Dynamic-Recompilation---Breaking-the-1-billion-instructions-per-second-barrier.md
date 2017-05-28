# Dynamic recompilation

No doubt, writing a fast emulator for the Web Browsers is hard. You have to deal with a lot of web technologies and none of them is naturally suited for this job. Nevertheless jor1k manages over 100 million instruction per seconds (MIPS) utilizing asm.js. But jor1k is still based on ordinary machine code interpretation. 

To speed up even more you have to take a look at other emulators such as [QEMU](http://www.qemu.org/) which is probably the most advanced and versatile emulator out there. It beats jor1k by one or two orders of magnitude in terms of speed. 
The technique behind QEMU is called just in time (JIT) recompilation or dynamic recompilation. It translates the machine code of one machine to another machine reducing almost all overhead. To accomplish this, it has to work on very low level and obviously, it can't run in the browser.

But what do you need to use the same technology in the browser?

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

### 7. ?✔? Patch already compiled modules
This is not supported. You have to recompile everything. But you can use tables with function pointers, which points to small code chunks.

# The first naive attempt (2014)

So it looks like, at least in theory dynamic recompilation can be used in the browser as well. And actually, I tried it, and the commit can be found [here](https://github.com/s-macke/jor1k/commit/5245fe71ae62ed1d2dca3b66c8ddd8f743df2360). It is completely based on JavaScript, because WebAssembly was not available at that time.

The results were devastating:

* Because of the way modern CPUs work you should only compile very small code pieces (from jump to jump). But to provide the compilers ten thousands of code chunks a second (obviously as JavaScript strings) simply does not work. I have never seen browsers crashing so fast than with my code.
* The code was more than ten times slower than without dynamic recompilation. The JavaScript engine was compiling all the time and I had to additionally manage the more complex state of the machine (tables of functions, heuristics, dirty pages). The CPU was mainly busy by doing function calls (see number 7 above). The technique asm.js was even worse, because the calls run through a Foreign Function Interface (FFI). The overhead is just so gigantic.

With these seemingly insoluble problems I gave up for more than two years.

# The second less naive attempt (2017)

Now, we have WebAssembly, a sort of byte code for the Internet to provide a better load-time-efficiency. In contrast to bare JaavaScript the code is denser and compiles faster. Unfortunately WebAssembly does not really solve the major problems I mentioned above. It is just a little bit more efficient. However it gave me new hope, that the problems might be solved in the future.
Fortunately two years later and working on the RISC-V emulator I am more experienced with low level computing and especially Linux. I came up with an idea. 

* Actually, what I want is to emulate the Linux operating system. Ignore other possible applications for now.
* The applications in Linux run in the so called user mode, which is much much restrict, bus also easier to handle. This is also the mode, in which the most time consuming code runs. Let's concentrate on this.
* The executable is usually not relocated in virtual memory, just the dynamic libraries.

So the idea is: **Recompile the whole binary executable before it is executed**

This solves the major problem. You compile only one module, e. g one function for an application.

Let's run through the details ...

### Patch Linux kernel ###
TODO

### Add controller program ###
TODO

### Add recompiler ###
TODO

[ELF executable recompiled to asm.js code](https://gist.github.com/s-macke/0d79d2ba78a022269cb7859a44174015)

# Demonstration

At the moment only one program is supported.

| Interpreted core | Recompiled core |
|------------------|-----------------|
| link: [Interpreted](http://s-macke.github.io/jor1k/demos/main.html?&cpu=asm) | link: [Dynamic](http://s-macke.github.io/jor1k/demos/main.html?&cpu=dynamic)
| start by typing `fbdemo` | start by typing `recompile /usr/bin/fbdemo`|
| ![asm.js core](http://jor1k.com/images/dynamic/asmjs.png) | ![recompile core](http://jor1k.com/images/dynamic/recompile.png) |








