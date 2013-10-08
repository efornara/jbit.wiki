Binaries
--------

Create an empty working directory and download **[jbit.exe](http://sourceforge.net/projects/jbit/files/jbit/Native/v1.2/jbit.exe/download)** (~130K) into it.

From now on, I assume you are using the command prompt and this is your current directory.

JBit targets Linux and other UNIX-like operating systems, so in Windows you only get a limited version of the simulator (it only supports the stdout device).

I should mention that the executable is cross-compiled using mingw32 on debian and only briefly tested on [wine](http://www.winehq.org/) before release. An old version was tested on a real Windows machine and worked fine, though.

Assembly (jbit)
---------------

Starting from version 1.2, jbit includes its own micro-assembler. Invoke notepad or any other text editor:

    notepad testjbit.asm

Type the following program:

    lda #'A'
    sta 2:0

If you know assembly 6502 already, you might not recognize 2:0. Because of its root in mobile phones, the preferred notation in JBit is *decimal* and 2:0 means page 2, offset 0. If this bothers you, you can use the more familiar hexadecimal notation:

    lda #'A'
    sta $200

You can also use a symbolic constant:

    .device "stdout"
    lda #'A'
    sta PUTCHAR

Whichever version you prefer, you can run it with:

    jbit testjbit.asm

jbit supports more than one "device". To see which devices your version of jbit can simulate, type:

    jbit -d ?

In Windows, it is only stdout. You can still write programs for other devices, though. Please, refer to [jbit(1)](http://efornara.github.io/jbit/jbit.1.html), in particular the IO2 section.

Installing cc65
---------------

For writing larger programs, or to program in C, you can use [cc65](http://oliverschmidt.github.io/cc65/index.html). I assume you have the *standard distribution* of cc65 installed correctly, i.e., you can start ca65, cl65, etc... See [Getting Started](http://oliverschmidt.github.io/cc65/getting-started.html) for info on how to do that.

Uncompress **[cc65-jbit.zip](http://sourceforge.net/projects/jbit/files/jbit/Native/v1.1/cc65-jbit.zip/download)** (~500K) in your working directory.

You should see some support files for cc65 that can be used to compile JB files (the binary format of the simulator).

Assembly (cc65)
---------------

Write an assembly file for the stdout device, testa65.s:

    ; testa65.s
        .include "xv65.inc"
    .code
        lda #'A'
        sta PUTCHAR
        brk

Generate the JB file:

    cl65 -t none -C xv65.cfg -o testa65.jb header.s testa65.s

Run the simulator:

    jbit testa65.jb

You are actually using the configuration of the xv65 device. That's because stdout is a (very limited) subset of xv65 (only the registers PUTCHAR and PUTUINT8) are available.

C
-

Write a C file for the stdout device, testc.c:

    /* testc.c */
    #include "_xv65.h"
    void main() {
        *(char*)PUTCHAR = 'A';
    }

Generate the JB file:

    cl65 -t none -C xv65.cfg -o testc.jb testc.c xv65.lib

Run the simulator:

    jbit testc.jb

xv65.lib includes a version of write(2) that relies on facilities only available on the xv65 device. What this means is that to use functions like printf(1), you have to override the version of write(2) provided by xv65.lib:

    #include <stdio.h>
    #include "_xv65.h"
    int __fastcall__ write (int, const void* buf, unsigned count) {
        const char *s = (const char *)buf;
        unsigned i;
        for (i = 0; i < count; i++)
            *(char *)PUTCHAR = s[i];
        return count;
    }
    void main() {
        printf("Hello, World!\n");
    }

Retrieving command line arguments is only possible on the xv65 device, so you should declare main as in the examples above (i.e. without argc and argv).
