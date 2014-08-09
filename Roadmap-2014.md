As usual: just a hint, no timeline and subject to change.

2.1.x
=====

_Main Focus: Windows and Arduino._

Primo: limited but usable first version, basic digital/analog pin usage (no time critical); experimental exposure of the IO memory.

Migration to embd: refactoring of the javascript version to use embd, and a win32 flavour of the native version.

Binary distribution: a good selection of jars (JBit, JBit1M and JBDoc), documentation formatted as HTML and the new win32 executable. 

Markdown-like format for jbdoc: markdown still not on the radar, but using a very limited subset of markdown sounds good.

2.2.x
=====

_Main Focus: Linux._

Primo: interrupts and some helpers for time critical code paths; IO memory consolidation / fixes.

Migration to embd: refactoring of the native version to use embd, and a x11 flavour of the native version in addition(?) to ncurses. Skeleton for IO2 in embd.

JBDoc: better conversion script (python?), basic (text-only) formatting by native (-h page|?), jbit invokable as man (for buildroot environments).

Debian: complete debian/raspbian package (with doc and samples).

2.3.x
=====

_Main Focus: MIDP._

Custom packager: PHP script to pick individual modules. Needs MySQL integration for Opera Mini.

JBDoc as Module: cleanup and memory usage optimization.

IO2: Load/Save short record from/to the RecordStore.

Gamekit: Simplified tilemap creation and some minimal themed selections of tilemap art.