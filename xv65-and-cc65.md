First, a quick note about the naming. I use heavily **[cc65](http://oliverschmidt.github.io/cc65/)**, which is a great project, and I also use a git fork of cc65 to make available an usable development environment. That doesn't mean that xv65 is part of cc65. xv65 is also influenced by **[xv6](http://pdos.csail.mit.edu/6.828/2012/xv6.html)**, another great project (itself influenced by UNIX version 6), so when I had to pick a name *"xv6 5"* seemed a good one. In practical terms, this means that if you have a problem with xv65, you shouldn't bother the official maintainer(s) of cc65.

With that aside, let's begin. I assume you are a C programmer and you are working on a Linux (I use debian stable).

Installing xv65
---------------

Get the source:

    git clone https://github.com/efornara/jbit

Enter into the native directory and compile the xv65 simulator:

    cd jbit/native
    make

If you are missing the development package for *ncurses* you can either install it and try again or you can edit the Makefile and comment out the offending lines:

    # microio: comment out if you don't have ncurses
    #          on BSD replace -lncurses with -lcurses
    OBJS += microio.o
    LIBS += -lncurses

If everything went well, you should now be able to invoke the simulator:

    ./jbit ../samples/hello.asm

and get the following:

    Hello, World!

The executable is self-contained, so, if you prefer, copy it somewhere in your path. You should then be able to run it from anywhere:

    cd ../samples
    jbit hello.asm

From now on, I will assume that you have jbit in your path.

Installing cc65
---------------

Get my version of cc65:

    git clone https://github.com/efornara/cc65

Compile it:

    cd cc65
    make

Enter into the xv65 samples directory and compile the samples:

    cd samples/xv65
    make

Try that everything went well:

    jbit hello.jb

If you already have cc65 installed and you are already familiar with it, you can get the jbit support files (xv65.cfg, xv65.lib, etc...) here: [cc65-jbit.zip](http://sourceforge.net/projects/jbit/files/jbit/v2.0.2/cc65-jbit.zip/download). The target none should work.

First program
-------------

*While still in the xv65 samples directory*, create a new file, first.c:

    void main() {
    }

Compile it:

    make first.jb

And run it:

    jbit first.jb

PEEK and POKE
-------------

Peeking and poking in the address space of a process is not very common on modern environments, so it might not be familiar to you. Here is how you do it.

First you need an address that doesn't point to plain memory. An address is nothing special; it's just a number... but you need the right one. For example, 512 in xv65. You then need to force the language to treat it like a pointer:

    (char*)512

Now you're set. You can write a char to the address 512 like this:

    *(char*)512 = 65;

And you can read a char from (the address) 512 like this:

    char c = *(char*)512;

But reading from 512 in xv65 is not very useful (you always get 0, no matter what you write into it). So, let's see what happens when you write into 512. Edit first.c:

    void main() {
        *(char*)512 = 65;
    }

Compile it and run it:

    make first.jb
    jbit first.jb

If you look carefully before the prompt, you should see the letter A. If you know your ASCII, you might know that 65 is the code for A. This was another way you could have written 65 into 512.

    *(char *)512 = 'A';

Every time you write into 512, a character is written to the standard output. You can use this side effect as a building block to write more complex programs:

    const char *s = "Hello, World!\n";
    void main() {
        int i;
        for (i = 0; s[i]; i++)
            *(char*)512 = s[i];
    }

Headers
-------

I don't known about you, but when I first studied C, the header line looked weird. Then I learned that stdio.h just contains a bunch of definitions: it's just a normal file. Then I learned that I was right the first time: the compiler is allowed to treat standard header files differently. My guess would be that no compiler bothers to treat them differently anyway, and, if they really need to treat them differently, they rely on a pragma somewhere. So maybe you can trick your compiler to treat your non-standard header files as standard header files. So maybe in theory I was right the first time and in practice I was right the second time. Anyway, you can include _xv65.h to get a bunch of defines (just numeric constants; no functions).

    #include <_xv65.h>
    void main() {
        *(char*)PUTCHAR = 'X';
    }

Requests
--------

512 (or PUTCHAR) is a *register* of xv65. Of course, xv65 really has no "hardware registers" as such, but the register of a real chip would not be much different. Imagine for example a small micro-controller connected to a device via a USB cable. Sending data might in fact be accomplished by writing each char in turn on something that to a programmer looks like a "memory location" (see for example [Memory-mapped I/O](http://en.wikipedia.org/wiki/Memory-mapped_I/O) on wikipedia).

The "device" xv65 is connected to is the host operating system. When you write into PUTCHAR, xv65 is calling the host putchar() behind the scenes. As you might know or expect, a modern operating system offers thousands of functions. That doesn't mean that xv65 has thousands of registers! In fact, PUTCHAR is an exception (it's too high level, provided mostly as a convenience) and the functions mapped are about 20. Surprisingly, these 20 or so functions are quite expressive. Now, if you really want to rush ahead and check that, yes, the majordomo was indeed the murderer, here is the link to the [last page](https://github.com/efornara/jbit/wiki/xv65:-syscalls).

If you are still reading, here is how you send a *request* in xv65. You write the function tag, syscall identifier, request type or whatever you prefer to call it into REQPUT, followed by its arguments. Since some requests have variable length, you need to write something into REQEND to signal that the request is complete.

    *(char*)REQPUT = REQ_SLEEP;
    *(char*)REQPUT = 10;
    *(char*)REQEND = 0;

This is essentially mapped to a call to sleep(10).

FRMDRAW and FRMFPS
------------------

Let's write a larger program (to avoid cluttering the page, I often omit the include and the enclosing main):

    int i;
    for (i = 0; i < 10; i++) {
        *(char*)PUTCHAR = 'X';
        *(char*)REQPUT = REQ_SLEEP;
        *(char*)REQPUT = 1;
        *(char*)REQEND = 0;
    }

That should print 10 Xs, waiting 1 seconds after each one, right? If you know your putchar() well, you know that this doesn't happen. putchar() is buffered, so you would need to call fflush(stdout) for the characters to appear. In xv65, *there is a register for that™*. It's called FRMDRAW.

    *(char*)FRMDRAW = 0;

Where is stdout? FRMDRAW is another convenience register and it's quite limited, so it can only be used for stdout. Which value you use when you write into it doesn't matter. If you're keeping track, for me FRMDRAW doesn't count towards the 20 or so mentioned above. Here is the complete program:

    int i;
    for (i = 0; i < 10; i++) {
        *(char*)PUTCHAR = 'X';
        *(char*)FRMDRAW = 0;
        *(char*)REQPUT = REQ_SLEEP;
        *(char*)REQPUT = 1;
        *(char*)REQEND = 0;
    }

Another convenience register is FRMFPS. If you set it to a value different than 0 (the default), FRMDRAW will sleep a little while (it uses nanosleep()). These registers come from the sister project of xv65, **[JBit](http://jbit.sourceforge.net)**, and are there mostly as a learning aid for people who have already used JBit. The name FRMFPS is a bit misleading: you write the desired number of frame per seconds multiplied by 4.

Here is the equivalent program without using SLEEP:

    int i;
    *(char*)FRMFPS = 4;
    for (i = 0; i < 10; i++) {
        *(char*)PUTCHAR = 'X';
        *(char*)FRMDRAW = 0;
    }

Fail-fast and Tracing
---------------------

When you send a request, you can check if it was successful by reading from REQRES. If it is non-zero, there was a problem. Testing it each time might be annoying, so you can enable an "exit when there is an error" mode:

    *(char*)ERREXIT = 1;

From now on, if a request fails or if you access unmapped registers in the IO range (512-767, 0x200-0x2ff), your program dumps the offending data to stderr and exits. This is especially useful when you're getting started.

If exiting is too drastic, you can enable tracing instead:

    *(char*)TRCLEVEL = 1;

You get the same information as with ERREXIT, but without the exiting. If you need to trace every request, you can use tracing level 2:

    *(char*)TRCLEVEL = 2;

To avoid cluttering the output, you might want to redirect stderr:

    jbit 2>trace.txt myprog.jb

Write 0 into ERREXIT / TRCLEVEL to revert back to the standard behaviour.