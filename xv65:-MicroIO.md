To help users moving from the MicroIO and to allow me to write beginner's tutorials targeting both, a few convenience registers available in MicroIO are carried over to xv65.

If you are already familiar with MicroIO, the major omission is keypad support (i.e. the buffer starting from KEYBUF). Supporting it would have been too invasive for xv65. If you need keypad support, you have to use the microio device.

Console
-------

In MicroIO, the console video memory is a 10x4 matrix of extended Latin1 characters starting from CONVIDEO and disposed in row-major order. In xv65, only the printable ASCII characters are available. In particular, the non-standard line-art characters (from 128 to 143) are not supported.

Here is how it works. When you write to the console video memory, xv65 enters a "microio emulation mode". Starting from that moment, when you write to FRMDRAW, instead of just flushing stdout, the display is also cleared and an ASCII representation of the console video memory is drawn. To revert back to "standard mode", use PUTCHAR to write a character, or, even better, CONESC to clear the screen.

Random Numbers
--------------

The register RANDOM works as expected.

On read: get a random number <= n (255 by default). On write: set n (if > 0), or swap the number generator (if == 0). There are two number generators: one (used by default) is initialized using the time at the start of the program, the other is initialized with a constant.
