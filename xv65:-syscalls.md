In its selection of which functions to make available, xv65 follows **[xv6]( http://pdos.csail.mit.edu/6.828/2012/xv6.html)** fairly closely. For a description see Chapter 0 <http://pdos.csail.mit.edu/6.828/2012/xv6/book-rev7.pdf> (~1 MB). There are some (minor) differences though, and they will be documented here.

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

Extra
-----

* ARGC
* ARGV
* ENV
* TIME

TODO
----

* FSTAT

Not Implemented
---------------

* SBRK
* MKNOD
* UPTIME
* LINK
