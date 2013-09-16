While writing simple demos with ASCII art is not the main focus of xv65, it should be possible. Adding a few helper registers was so cheap (a few lines of code on the simulator side) that not doing do so seemed a crime to me.

Environment
-----------

You can get the size of the console by reading from CONCOLS and CONROWS:

    LDX CONCOLS
    LDY CONROWS

Note that if you are running on a graphics display, the size of the console might change. There is no way to be notified: you have to poll at each frame.

If you want to find out more about which codes you can use, you can send an ENV request. For an example of how to do that, see [xtermpal.s](https://github.com/efornara/cc65/blob/master/samples/xv65/xtermpal.s). Here is the relevant fragment:

    .byte REQ_ENV
    .word buf
    .word 6
    .byte "TERM", 0

Note that I'm using a small buffer (6 bytes) because I only need to make sure that TERM  is equal to "xterm". If you need to be more flexible, REQ_ENV returns how much space you need in REQDAT.

Printing Bytes
--------------

Escape codes often embed decimal numbers that can be a pain to format in 6502 assembly. Also note that the CPU in JBit does not support BCD. You can write a decimal number from 0 to 255 to stdout by writing it into PUTUINT8. For example, this:

    LDA #100
    STA PUTUINT8

writes the characters '1', '0', '0' to stdout. Just like PUTCHAR, PUTUINT8 is buffered.

Random Numbers
--------------

The register RANDOM has been imported from microio, here is its (admittedly terse) specification:

On read: get a random number <= n (255 by default). On write: set n (if > 0), or swap the number generator (if == 0). There are two number generators: one (used by default) is initialized using the time at the start of the program, the other is initialized with a constant.

Unix
----

I'm not experienced in writing demos, so I'm not be the best person to give out advice. However, if you have a Windows background, it might not be apparent how you can get certain effects. here are some tips.

In Unix-like operating systems, you can do a lot by using files. For example, in Linux you can access a joystick by opening "/dev/input/js0" (see [joystick-api.txt](https://github.com/torvalds/linux/blob/master/Documentation/input/joystick-api.txt) in the Linux kernel documentation). Note that, at least at this stage, xv65 does not provide mapping to ioctl(2).

Instead of files and ioctl, I personally consider using processes and pipes inherently cleaner and more portable. Suppose you have a native, high-quality SID synthesizer that takes its commands from stdin. You can PIPE, FORK, CLOSE, DUP, EXEC... to get a communication channel to the synthesizer. Something like this (in C, for notational convenience; sys.c is [here](https://github.com/efornara/cc65/blob/master/samples/xv65/sys.c)):

    unsigned char sid_fd;

    struct {
        unsigned char reg;
        unsigned char val;
    } sid_cmd;

    void sid_open() {
        // setup sid_fd; code omitted; see test_pipe in sys.c
    }

    void sid_send() {
        write(sid_fd, &sid_cmd, sizeof(sid_cmd));
    }

A fragment like this would then be used to send commands to the synthesizer:

    sid_cmd.reg = SID_FREQLO1;
    sid_cmd.val = 10;
    sid_send();

Of course on a real demo you might want to batch multiple SID commands and issue a single WRITE request.

Note that this setup does the right thing: if you have a multicore CPU, the operating system can schedule the synthesizer to run on a different core. Where can you find a SID synthesizer that takes its commands from stdin? I couldn't, so I wrote my trivial interface to [resid](http://www.zimmers.net/anonftp/pub/cbm/crossplatform/emulators/resid/index.html). You can find it here: **[sidpipe](https://github.com/efornara/sidpipe)**.

Anyway, these are just ideas and I'm not an expert. You're welcome to experiment, and if you're missing something, you're welcome to fork.
