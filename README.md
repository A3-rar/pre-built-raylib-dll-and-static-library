# These are the pre-built library files of raylib library created by @raysan5.

-simply place the files in the corresponding folders of your compiler's directory. it contains a (.a) file for statically linking raylib programs.
-the simply add static arguments in your g++ command.

`
g++ <filename><.c/.cpp> -o <filename>.exe -static -lraylib -lwinmm
`

add
`
-mwindows
`
to disable console window