# These are the pre-built library files of raylib library for windows-desktop, the raylib library was created by @raysan5.

simply place the `include` and `lib` folders in the directory of your compiler Ex. `C:\msys64\ucrt64`. it contains a `.dll` if linked dynamically. just put the `.dll` file in the same directory as the `.exe` of your program. 
then simply add static arguments in your g++ command.


Example
`
g++ <filename><.c/.cpp> -o <filename>.exe -static -lraylib -lwinmm
`

add
`
-mwindows
`
to disable console window

### The raylib library can be easily built by anyone by downloading the source code from @raysan5 repository.

1. make sure you have installed `gcc` and `mingw32-make` and their environment variables are set.
2. download the source code for raylib from the `@raysan5` repo
3. navigate using your terminal to `raylib/src` 
4. enter in your terminal `mingw32-make clean`
5. enter in your terminal `mingw32-make PLATFORM=PLATFORM_DESKTOP RAYLIB_LIBTYPE=SHARED`