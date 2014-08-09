JBit (J2ME) so far followed a date-based release number (e.g. JBit-20110605). Since a number like 20110605 does not follow the MIDP common practices and might have caused problems on some Phones / WAP Hosting services, the following rule has been used to produce the components of the MIDP version field:

* 1
* Year of release - 2007
* Release number within the year (0-based)

JBDoc started with 1.0.0 but soon moved to follow the JBit (J2ME) convention.

JBit (native) uses a more traditional format, but to avoid confusion with previous J2ME versions, the release is qualified with the ugly "native / javascript" tag.

The idea is to merge the repositories (*not* the J2ME / native code bases), using git on github as upstream and git on sourceforge as backup, and to switch to the more traditional version numbering scheme (with 2.0.0 to mark the full integration).

JBit (J2ME)
===========

An update is long overdue. There is a known bug on modern Nokia phones that hopefully should be easily discovered and fixed using their nice Remote Device Access service. There is also a known bug when using Paint on Samsung phones that just awaits a two-line fix.

A couple of very minor features are also planned: instruction / cycle count on HALT (useful to study algorithms) and finer color steps in Paint.

Other than that, some playing around with the ant script and the directory structure to prepare for the merge is likely.

JBit (native)
=============

This is a young code base, so the focus is mostly on bug fixing and consolidation. A couple of little things that couldn't make it to the first public release (1.2) are likely to appear before the merge: the LSEEK syscall and an equivs script to produce debian packages. JBDoc integration (see below) might produce some change in the asm format.

JBDoc
=====

JBDoc is here to stay. There are nicer alternatives (markdown for example seems very nice), but the focus of JBDoc on feature phones is invaluable. Some feature phones cannot read text files, and moderately large HTML pages are known to crash their browser. It goes without saying that a mechanism to download technical documentation and conveniently read it off-line on a feature phone is essential for JBit. Apart from [jbit(1)](http://efornara.github.io/jbit/jbit.1.html), that includes future documentation for xv65. 

Beside the the usual playing around with the directory structure to prepare for the merge, changing the jbdoc format to integrate better with the asm format and to gain the ability to interleave documentation and code would be very nice.

Some new documentation would also be nice.