# Compiling Ren-C

## General remarks

Download and unzip the latest sourcecode from the repository.
Download the most recent executable for your platform from the download page.

## Compiling on macOS

Before starting, install XCode on the Mac.
Place the executable in the sources' make folder
Start a Terminal.
Change directory to the make folder.
Set the chmod 755 for the program.

Either follow the instruction on the readME to compile or start the Ren-C program

    ./ren-c-<filespec>

then choose a compilation mode and start a compilation.
Because the Ren-C console has opened there is a slightly different compile string to be used:

    do/args %make.r "CONFIG=configs/generic.r DEBUG=asserts"

Now sit back and relax.

In the make folder a new executable/program appears! 

## Concluding remark

Now you are ready to change the sources and see how they work out after compiling them!


