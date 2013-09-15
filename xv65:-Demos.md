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

Escape codes often embed decimal numbers that can be a pain to format in 6502 assembly. Also note that the CPU in JBit does not support BCD. You can send a decimal number from 0 to 255 by writing it into PUTUINT8. For example, this:

    LDA #100
    STA PUTUINT8

Write the characters '1', '0', '0' to stdout. Just like PUTCHAR, PUTUINT8 is buffered.

Unix
----

I'm not experienced in writing demos, so I'm not be the best person to give out advice. However, if you have a Windows background, it might not be apparent how you can get certain effects.

In Unix-like operating systems, you can do a lot by using files. For example, in Linux you can access a joystick by opening "/dev/input/js0" (see joystick-api.txt in the Linux kernel documentation). Note that, at least at this stage, xv65 does not provide mapping to ioctl(2).

Instead of files and ioctl, I personally consider using processes and pipes inherently cleaner and more portable. Suppose you have a native, high-quality SID synthesizer that takes its commands from its stdin. You can PIPE, FORK, CLOSE, DUP, EXEC... to get a communication channel to it. Something like this (in C, for notational convenience):

    unsigned char sid_fd;

    struct {
        unsigned char reg;
        unsigned char val;
    } sid_cmd;

    void sid_open() {
        // setup sid_fd; code omitted; see sys.c - test_pipe in my cc65 fork
    }

    void sid_send() {
        write(sid_fd, &sid_cmd, sizeof(sid_cmd));
    }

You can send commands to the synthesizer like this:

    sid_cmd.reg = SID_FREQLO1;
    sid_cmd.val = 10;
    sid_send();

Note that this setup does the right thing: if you have a multicore CPU, the synthesizer can run on a different core.

Anyway, these are just ideas and I'm not an expert. You're welcome to experiment, and if you're missing something, you're welcome to fork.
