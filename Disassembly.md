The disassembler performs the opposite of the `asm` task - translates the bytecode back into assembly language.

It is important to understand that the “restored” file will not be 100% consistent with the original.

Indeed, in the `.cor` file there is no information about comments that are ignored during translation, as well as about label names, which are replaced with numerical equivalents during processing.

Therefore, the file that originally looked like this ...:

`` ``
.name "Batman"
.comment "This city needs me"

loop:
        sti r1,%: live,% 1
live:
        live% 0
        ld% 0, r2
        zjmp%: loop
`` ``

... after "recovery" from the bytecode it will look a little different:

`` ``
.name "Batman"
.comment "This city needs me"

sti r1,% 7,% 1
live% 0
ld% 0, r2
zjmp% -19
`` ``