**WARNING**: If you like some of these projects and are tempted to start one of them, please let me know. If I ever do any of this, I might do it [swiftly](http://efornara.blogspot.com/2013/09/six-years-and-two-weeks.html). That of course excludes documentation: it will not happen swiftly and I am pretty confident nobody is eager to do it on my behalf ;-) 

CPU Code Refactory
------------------

Some day I might blog about the ugly mess that is the CPU emulation code. The major problem with that code is that it pretty much works. It was brutally converted from Java to JavaScript in a couple of hours, and brutally converted from Java to C++ in another couple of hours. It responded to the abuse by running any 6502/C code I have thrown at it. What can I do? That code does not want to die.

I don't have any problems living with some ugly code hidden somewhere running fine, but some future directions might make a refactoring worthwhile. Arduino needs different trade-offs (compactness of the code is crucial) and PHP is different enough from Java/JavaScript/C++ that making the code works might be beyond a few search and replace.

Arduino
-------

I would like to do two things:

* A real MicroIO (I am thinking: 6502 emulation in C, Nokia 1100 display, 12-key keypad)

* A new jbit device targeting [Arduino Uno](http://arduino.cc/en/Main/arduinoBoardUno).

The 6502 emulation on a ATmega is certainly feasible and a quick google showed a couple of people having done just that. The limited amount of SRAM is not really a problem for most programs (JBit J2ME has always done copy on write of pages to cope with phones with just 20K-30K of Java heap space).

Batch Simulator
---------------

The stdout device might come in handy to allow batch simulations (using PHP, for availability) from text browsers like lynx or very old browsers like Netscape Navigator 3 running on some refurbished Windows 95 PC and accessing the Internet using a satellite link in the middle of nowhere.

A tweet bot running a short program on demand should also be feasible. An SMS bot is likely out of reach for non-technical reasons.

JBDoc
-----

The most common question I get is: "When will you write some more documentation?". I should probably blog about that too. Here is my wishlist that I am pretty sure will never come true:

* Set A: 6502 Programming and Reference. Data Structures (structs, vectors, lists, trees).
* Set B: IO2 Programming and Reference.
* Set C: xv65 - From 6502 to C and from C to 6502.
* Set D: Real programs with commentaries, e.g. snake (see [JBit-E1.pdf](http://jbit.sourceforge.net/doc/JBit-E1.pdf), ~250K).

Also:
-----

* J2ME: A new gamekit.
* Native: Win32/X11 MicroIO device emulation.
* Javascript: A (limited) version for mobile phones.
* Javascript: IO2 device emulation using HTML5 Canvas.
* IO2: RecordSet support (load/save records on the Store).
* IO2: PMIDGEN request - a midi encoder.
* IO2: Drawing primitives.
* ~~Raspberry Pi: A jbit/cc65 micro distribution~~ [done](https://github.com/efornara/jbit/wiki/Raspberry-Pi).
* Math coprocessor inside the IO chip.
* ...