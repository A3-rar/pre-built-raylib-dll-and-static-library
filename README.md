# These are the pre-built library folders of raylib library created by @raysan5.

simply place the `include` and `lib` folders in the directory of your compiler Ex `C:\msys64\ucrt64` . it contains a (.a) file for statically linking raylib programs.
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
