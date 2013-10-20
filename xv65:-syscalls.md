In its selection of which syscalls to make available, xv65 follows **[xv6](http://pdos.csail.mit.edu/6.828/2012/xv6.html)** fairly closely. For a description of the xv6 system interfaces, see its textbook / commentary here: [book-rev7.pdf](http://pdos.csail.mit.edu/6.828/2012/xv6/book-rev7.pdf) (~1 MB, Chapter 0 is particularly relevant). There are some (minor) differences, though.

The best starting point to find out how to format the requests is my fork of cc65. You could study the source of xv65.lib [here](https://github.com/efornara/cc65/tree/master/libsrc/xv65), but a better place is probably [sys.c](https://github.com/efornara/cc65/blob/master/samples/xv65/sys.c).

Implemented
-----------

* FORK
* EXIT
* WAIT
* PIPE
* READ
* KILL
* EXEC
* FSTAT
* CHDIR
* DUP
* GETPID
* SLEEP
* OPEN
* WRITE
* UNLINK
* MKDIR
* CLOSE

Unlike in xv6, in xv65 EXIT accepts an optional return status and KILL an optional signal. FSTAT provides only mode and size.

Extra
-----

There are few syscalls to get info about the process starting environment:

* ARGC
* ARGV
* ENV

Also, two additional syscalls are available:

* TIME
* RMDIR

TIME seemed too easy and too useful not to implement. Unlike in xv6, in xv65 UNLINK cannot be used to remove directories, so RMDIR has been implemented.

Not Implemented
---------------

* SBRK
* MKNOD
* UPTIME
* LINK

Unless (until?) xv65 gets memory protection, SBRK is not useful. MKNOD and UPTIME are more oriented toward administrators. At least at this stage, LINK is not supported. RENAME could have been easily implemented as well. The line had to be drawn somewhere. As a guideline, I've used a typical, high-level, non-specialized use case: creating a temporary directory, entering into it, creating a few temporary regular files and cleaning up afterwards. Scenarios like this are easily and directly supported. For more complex scenarios (e.g. creating devices and symbolic links), you can of course still FORK and EXEC to invoke mknod(1), uptime(1), link(1), mv(1), ls(1), etc...