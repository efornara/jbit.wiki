JBit targets Linux and other UNIX-like operating systems, so in Windows you only get a very limited simulator (it comes with just the "simple" device), but you also get the support files for cc65 that can be used to compile JB files to be installed in a mobile phone running the MIDP version of JBit.

Download Link: **[windows.zip](http://sourceforge.net/projects/jbit/files/jbit/Resources/windows.zip/download)** (520K).

I assume you have the *standard distribution* of [cc65](http://oliverschmidt.github.io/cc65/index.html) working on Windows, i.e., you can get a prompt from where you can start ca65, cl65, etc... See [Getting Started](http://oliverschmidt.github.io/cc65/getting-started.html) for info on how to do that.

Just unzip windows.zip into a new empty directory. From now on, I assume you are working from this directory.

Assembly
--------

Compose an assembly file for the simple device, or just download [hello.s](https://raw.github.com/efornara/cc65/master/samples/xv65/hello.s).

Generate the JB file:

    cl65 -t none -C xv65.cfg -o hello.jb header.s hello.s

Run the simulator:

    jbit -d simple hello.jb

C
-

Compose a C file for the simple device, or just download [scratch.c](https://raw.github.com/efornara/cc65/master/samples/xv65/scratch.c).

Generate the JB file:

    cl65 -t none -C xv65.cfg -I . -o scratch.jb scratch.c xv65.lib

Run the simulator:

    jbit -d simple scratch.jb

JBit
----

Compose an assembly file for JBit, or just download [smile.s](https://raw.github.com/efornara/cc65/master/samples/jbit/smile.s).

Generate the JB file:

    cl65 -t none -C jbit.cfg -o smile.jb header.s smile.s

Copy the generated JB file to a mobile phone and, from within the JBit midlet, use the Files module to import it.

The "simple" Device
-------------------

The "simple" device is quite limited, but it's enough to get you started with JBit.

**Registers**

* PUTCHAR and PUTUINT8
* FRMDRAW and FRMFPS
* RANDOM
* Request support registers (REQPUT, REQPTRLO, etc...)

**Requests**

* ARGC
* ARGV
* ENV
