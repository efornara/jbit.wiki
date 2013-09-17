Binaries
--------

**jbit.exe**

JBit targets Linux and other UNIX-like operating systems, so in Windows you only get a very limited simulator (it comes with just the tty device).

Download Link: **[jbit.exe](http://sourceforge.net/projects/jbit/files/jbit/Native/jbit.exe/download)** (~100K).

It is cross-compiled on debian and tested on wine, so it might not work. An old version was tested on a real Windows machine and worked fine, though.

**cc65-jbit.zip**

Support files for cc65 that can be used to compile JB files.

Download Link: **[cc65-jbit.zip](http://sourceforge.net/projects/jbit/files/jbit/Native/cc65-jbit.zip/download)** (~500K).

I assume you have the *standard distribution* of [cc65](http://oliverschmidt.github.io/cc65/index.html) working on Windows, i.e., you can get a prompt from where you can start ca65, cl65, etc... See [Getting Started](http://oliverschmidt.github.io/cc65/getting-started.html) for info on how to do that.

Create a empty directory, and copy into it jbit.exe and the content of cc65-jbit.zip. From now on, I assume you are using the command prompt and working from this directory.

Assembly
--------

Write an assembly file for the tty device, testasm.s:

    ; testasm.s
        .include "xv65.inc"
    .code
        lda #'A'
        sta PUTCHAR
        brk

Generate the JB file:

    cl65 -t none -C xv65.cfg -o testasm.jb header.s testasm.s

Run the simulator:

    jbit testasm.jb

C
-

Write a C file for the tty device, testc.c:

    /* testc.c */
    #include "xv65.h"
    void main() {
        *(char*)PUTCHAR = 'A';
    }

Generate the JB file:

    cl65 -t none -C xv65.cfg -o testc.jb testc.c xv65.lib

Run the simulator:

    jbit testc.jb

JBit
----

Write an assembly file for the [JBit IO](http://jbit.sourceforge.net/jbdoc/ioprg1.html) device, or just download [smile.s](https://raw.github.com/efornara/cc65/master/samples/jbit/smile.s).

Generate the JB file:

    cl65 -t none -C jbit.cfg -o smile.jb header.s smile.s

Copy the generated JB file to a mobile phone and, from within the [JBit MIDLet](http://jbit.sourceforge.net/download.html), use the Files module to import it.

The tty Device
-------------------

The tty device is a very limited edition of the xv65 device (this is why in the examples above the xv65 headers were recycled), but it's enough to get you started. It only supports the following registers:

* PUTCHAR
* PUTUINT8
* FRMDRAW
* FRMFPS
