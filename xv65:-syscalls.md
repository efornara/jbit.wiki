In its selection of which functions to make available, xv65 follows **[xv6](http://pdos.csail.mit.edu/6.828/2012/xv6.html)** fairly closely. For a description of the xv6 system interfaces see its textbook / commentary here: [book-rev7.pdf](http://pdos.csail.mit.edu/6.828/2012/xv6/book-rev7.pdf) (~1 MB, Chapter 0 is particularly relevant). There are some (minor) differences though, and they will be documented here.

Note that the syscalls have no C mapping (yet?).

Implemented
-----------

* FORK
* EXIT
* WAIT
* PIPE
* READ
* KILL
* EXEC
* CHDIR
* DUP
* GETPID
* SLEEP
* OPEN
* WRITE
* UNLINK
* MKDIR
* CLOSE

Unlike in xv6, in xv65 EXIT accepts an optional return status and KILL an optional signal.

Extra
-----

* ARGC
* ARGV
* ENV
* TIME

ARGC, ARGV and ENV are a mechanism to get the process starting environment. TIME seemed too easy and too useful not to implement.

TODO
----

* FSTAT
* LINK

Likely to be a bit different.

Not Implemented
---------------

* SBRK
* MKNOD
* UPTIME

SBRK is useless in xv65. MKNOD and UPTIME are more administration oriented; you can of course still FORK and EXEC to invoke mknod(1) and uptime(1) if you need the missing functionality.