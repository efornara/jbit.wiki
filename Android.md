A version of jbit compiled for Android is available. It should work on any ARM Android version 1.6 or later.

Minimal usage
-------------

In this page, I assume that you have installed Jack Palevich's terminal. Other (good) terminals should also work.

Download **[jbit-android-arm-pie.bin](http://sourceforge.net/projects/jbit/files/jbit/v2.0.0/jbit-android-arm-pie.bin/download)** (~157K) for Android 4.1+, or **[jbit-android-arm-nopie.bin](http://sourceforge.net/projects/jbit/files/jbit/v2.0.0/jbit-android-arm-nopie.bin/download)** (~149K) for Android <4.1 into your phone, noting the location of the file (e.g. /mnt/sdcard/Download).

From the terminal, go to a directory where you can make files executable:

    u0_a51@android:/ $ cd
    u0_a51@android:/data/data/jackpal.androidterm/app_HOME $

Copy jbit there and change its permissions:

    ...app_HOME $ cat /mnt/sdcard/Download/jbit-android-arm-pie.bin >jbit
    ...app_HOME $ chmod 700 jbit

Switch to an editor capable of creating ASCII text files and create, for example, a program named /mnt/sdcard/tmp/hello.txt:

    lda #'X'
    sta 2:0
    lda #10
    sta 2:0

Switch back to the terminal and run it:

    ...app_HOME $ ./jbit /mnt/sdcard/tmp/hello.txt
    X

Using kbox
----------

Bare Android can be quite inconvenient, so I recommend using a more powerful environment like kbox, and maybe an advanced soft keyboard like the Hacker's Keyboard.

A minimal installation of kbox can be quite small and can easily fit in the internal memory of a low-end phone. To install it, follow the instructions that you can find [here](http://www.kevinboone.net/kbox3.html) (kbox3). Previous versions of kbox should also work.

The installation of jbit is similar to the above:

    vbox$ cp /android_root/mnt/sdcard/Download/jbit-android-arm-pie.bin /bin/jbit
    vbox$ chmod 700 /bin/jbit

Since jbit is linked with the bionic runtime, it should play well with the kbox fakeroot environment.

Using cc65 (with kbox)
----------------------

Here I assume you are working in a kbox environment.

Download **[cc65-android-arm-pie.tar.gz](http://sourceforge.net/projects/jbit/files/jbit/v2.0.0/cc65-android-arm-pie.tar.gz/download)** (~1.1M) for Android 4.1+, or **[cc65-android-arm-nopie.tar.gz](http://sourceforge.net/projects/jbit/files/jbit/v2.0.0/cc65-android-arm-nopie.tar.gz/download)** (~1.1M) for Android <4.1 into your phone, noting the location of the file (e.g. /mnt/sdcard/Download).

To avoid having to modify the provided environment script, uncompress it in /opt:

    vbox$ mkdir /opt
    vbox$ cd /opt
    opt$ tar xzf /android_root/mnt/sdcard/Download/cc65-android-arm-pie.tar.gz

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

You can now run the resulting hello.prg with a C64 emulator like Frodo.

The remaining runtimes are in **[cc65-android-extra.tar.gz](http://sourceforge.net/projects/jbit/files/jbit/v2.0.0/cc65-android-extra.tar.gz/download)** (~6.7M).

Tested on Jelly Bean and Lollipop.

Using cc65 (without kbox)
-------------------------

On old phones, using kbox might not be an option. You can still use cc65, but the installation procedure is a little more involved.

Download busybox-armv5l from https://busybox.net/downloads/binaries/ and use it to uncompress the archive:

    ...app_HOME $ cat /mnt/sdcard/Download/busybox-armv5l >busybox
    ...app_HOME $ chmod 700 busybox
    ...app_HOME $ ./busybox tar xzf /mnt/sdcard/Download/cc65-android-arm-pie.tar.gz

You should then edit cc65/vars to change /opt/cc65 into something like /data/data/jackpal.androidterm/app_HOME/cc65:

    ...app_HOME $ ./busybox vi cc65/vars

To use cc65, you can now type:

    ...app_HOME $ . cc65/vars

It might be a good idea to move busybox and jbit into the cc65/bin directory:

    ...app_HOME $ mv busybox cc65/bin
    ...app_HOME $ mv jbit cc65/bin

and maybe create a couple of links:

    ...app_HOME $ cd cc65/bin
    ...bin $ ln -s busybox vi
    ...bin $ ln -s busybox cp

Tested on a real Android 2.2 phone and on the Android 1.6 emulator.