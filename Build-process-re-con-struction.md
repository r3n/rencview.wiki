The build process for REN-C is a process that takes over the conventional task done with MAKE and MAKEFILE.
This has been done because it is historically that REBOL can be build for a lot of platforms and maintaining all different makefiles became a task on it's own. 

Hence REBOL to the rescue..
except..
it is now unclear how this process is structured and how pieces are falling in place.

This document is for all small contributions to fill in the puzzle.

On my Mac the building is using direct compiling of the source code using gcc.
So no in between makefile used. And obviously not nmake or using Visual Studio.

The sources are collected and the flags and a bunch of compile statement is run:
gcc -c to compile just the compile steps creating .o object files.
Last step is gcc -o r3 the linking of all created object files into the r3 output file.

Where is the r3 coming from? It is hardcoded.
For a view version should there be a difference in compiling a Core and a View version?
r3 for normal R3/Core and r3view for the R3/VIEW?

