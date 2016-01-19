A version of jbit compiled for Android is available. It should work on any ARM Android version 1.6 or later. Tested on Jelly Bean and Lollipop.

Minimal usage
-------------

In this page, I assume that you have installed Jack Palevich's terminal. Other (good) terminals should also work.

Download **[jbit-android-arm.bin](http://sourceforge.net/projects/jbit/files/jbit/v2.0.0/jbit-android-arm.bin/download)** (~157K) into your phone, noting the location of the file (e.g. /mnt/sdcard/Download).

From the terminal, go to a directory where you can make files executable:

    u0_a51@android:/ $ cd
    u0_a51@android:/data/data/jackpal.androidterm/app_HOME $

Copy jbit there and change its permissions:

    u0_a51@android:/data/data/jackpal.androidterm/app_HOME $ cat /mnt/sdcard/Download/jbit-android-arm.bin >jbit
    u0_a51@android:/data/data/jackpal.androidterm/app_HOME $ chmod 700 jbit

Switch to an editor capable of creating ASCII text files and create, for example, a program named /mnt/sdcard/tmp/hello.txt:

    lda #'X'
    sta 2:0
    lda #10
    sta 2:0

Switch back to the terminal and run it:

    u0_a51@android:/data/data/jackpal.androidterm/app_HOME $ ./jbit /mnt/sdcard/tmp/hello.txt
    X

Using kbox
----------

Bare Android can be quite inconvenient, so I recommend using a more powerful environment like kbox, and maybe an advanced soft keyboard like the Hacker's Keyboard.

A minimal installation of kbox can be quite small and can easily fit in the internal memory of a low-end phone. To install it, follow the instructions that you can find [here](http://www.kevinboone.net/kbox3.html). Previous versions of kbox should also work.

The installation of jbit is similar to the above:

    vbox$ cp /android_root/mnt/sdcard/Download/jbit-android-arm.bin /bin/jbit
    vbox$ chmod 700 /bin/jbit

Since jbit is linked with the bionic runtime, it should play well with the kbox fakeroot environment.

Using cc65
----------

I assume you are working in a kbox environment.

Download **[cc65-android-arm.tar.gz](http://sourceforge.net/projects/jbit/files/jbit/v2.0.0/cc65-android-arm.tar.gz/download)** (~1.4M) into your phone, noting the location of the file (e.g. /mnt/sdcard/Download).

To avoid having to modify the provided environment script, uncompress it in /opt:

    vbox$ mkdir /opt
    vbox$ cd /opt
    opt$ tar xzf /android_root/mnt/sdcard/Download/cc65-android-arm.tar.gz

To use cc65, set a few environment variables:

    opt$ source /opt/cc65/vars

You can now test that everything works:

    opt$ cd
    vbox$ vi hello.c
    vbox$ cat hello.c
    #include <stdio.h>

    void main() {
      printf("Hello, World!\n");
    }
    vbox$ cl65 hello.c
    vbox$ jbit hello
    Hello, World!

By default, this version of cc65 targets xv65, and, to save space, most of the runtimes for the other targets have been removed. However, the c64 runtime has been kept:

    vbox$ cl65 -t c64 hello.c
    vbox$ cp hello /mnt/sdcard/tmp/hello.prg

You can now run the resulting hello.prg with an C64 emulator like Frodo.
