# Assembler syntax

The assembly language obeys the rule "In one line - one instruction."

> An instruction or operator (English statement) is the smallest autonomous part of a programming language; team or set of commands. A program is usually a sequence of instructions.

Source: [Operator (programming) - Wikipedia] (https://ru.wikipedia.org/wiki/Operator_ (programming))

Empty lines, comments, as well as extra tabs or spaces are ignored.

## A comment

There is a constant `COMMENT_CHAR` in the header ʻop.h`. It determines which character, indicates the beginning of the comment.

In the file provided, it is octotorp - `#`.

That is, everything between the `#` character and the end of the line will be taken as a comment.

A comment can be located anywhere in the file.

Example # 1:

````
# UNIT Factory
# is a programming school
````

Example # 2:

````
ld% 0, r2 # And it is located in UNIT City
````

## Alternative comment

In the provided archive `vm_champs.tar` along the path` champs / examples` you can find the file `bee_gees.s` with the champion code, which the original program` asm` translates into byte code without errors.

There are two kinds of comments in the code of this champion:

* standard, which was discussed above;
* alternative, about which there is no information in subject'e.

This alternative view differs from the standard and described in subject only in the symbol of the beginning of the comment. Instead of octotorp (`#`), `;` appears here.

An example of using a comment of this type:

````
sti r1,%: live,% 1; UNIT City is placed in Kyiv, Ukraine
````

### How to live with it?

This type of comment is not described in subject, but is supported by the original translator. Therefore, we most likely do not have to process it.

But still add his support to our project. To do this, the following line will be added to the `op.h` header file:

````
# define ALT_COMMENT_CHAR ';'
````

> This will be the second (the first-reduction to Norm'e) and the last change that we will make to the file `op.h`.

## Champion Name

In the file with the code of the champion his name must be defined. To do this, in assembler there is a command whose name is defined in the constant `NAME_CMD_STRING`. In the provided `op.h` file, this is` .name`.

That is, after the `.name` command, a line with the name of our champion should follow:

````
.name "Batman"
````

The line length must not exceed the number specified in the constant `PROG_NAME_LENGTH`. In the provided file, it is equal to `128`.

By the way, an empty string can also be used as a champion name:

````
.name ""
````

But the complete absence of a line is already an error:

````
.name
````

## Champion Comment

Also in the file with the extension `.s` the champion comment should be defined.

The command to help do this is contained in the constant `COMMENT_CMD_STRING` of the file` op.h`. In the file provided, this is `.comment`.

The length of the comment line is limited by the constant `COMMENT_LENGTH`. In the provided `op.h` file, its value is` 2048`.

At its core, the `.comment` command is very similar to` .name` and behaves similarly in cases with an empty string and in cases with its complete absence.

## Other teams

In some files with the extension `.s`, which were provided to us as an example, a command such as` .extend` was encountered.

This command, like any other other than `.name` and` .comment`, is not described in subject'e and the original translator is defined as erroneous.

In the same way we will handle similar teams.

## Executable code

The champion executable code consists of instructions.

For the assembler language, the “One line - one instruction” rule applies. And the symbol for ending an instruction in this language is a line feed. That is, instead of the `;` character familiar in the C language, the `\ n` character appears here.

Based on this rule, we must remember that ** even after the last instruction, the line feed ** should follow. Otherwise, `asm` will display an error message.

Each instruction consists of several components:

### Tag

The label consists of characters that were defined in the constant `LABEL_CHARS`. In the sample file, this is `abcdefghijklmnopqrstuvwxyz_0123456789`.

That is, the label cannot contain characters that are not specified in `LABEL_CHARS`.

And the label itself must be followed by the symbol defined in the constant `LABEL_CHAR`. In the sample file, this is the `:` character.

#### Why do we need tags?

A label indicates an operation that immediately follows. It is for one operation, and not for their unit.

````
.name "Batman"
.comment "This city needs me"

loop:
        sti r1,%: live,% 1 # <- The loop label indicates this operation
live:
        live% 0 # <- The label live indicates this operation.
        ld% 0, r2 # <- And no label indicates this operation
        zjmp%: loop
````

The task of labels is to simplify our life, or rather the process of writing code.

To fully appreciate their role, let's imagine a world without labels.

As we know, the champion code written in assembly language after the translator program works will turn into many bytes represented in the hexadecimal notation. And it is just such a bytecode that the virtual machine will execute.

Suppose we need to organize a loop in which the `live` operation is performed over and over again. To do this, we have the operation `zjmp`, which can transfer us to the Nth number of bytes forward or backward.

In this case, we need to return to the `live` operation again after each iteration of the loop. But how many bytes are it back? To find out, you need to find out how many bytes in the bytecode the operation code and its argument will occupy.

As we learn later, the operation code `live` takes 1 byte, and its only argument needs 4 bytes.

It turns out we need to go back 5 bytes back:

````
live% 1
zjmp% -5
````

Not so difficult, but still, such calculations take time. And it would be much simpler just to write "switch to the operation of` live` ". For this, there are labels.

We simply create a label for the `live` operation we need and pass it to the` zjmp` operation:

````
loop: live% 1
         zjmp%: loop
````

From the point of view of translating assembler code to bytecode, both examples are absolutely identical. During operation, the `asm` program will calculate how many bytes ago the` loop` label indicates and replace it with the number `-5`.

So, for the final result it does not matter at all what was used. It's just that writing code using labels is much more convenient.

#### Record Forms

There are several approaches to writing a label:

````
marker:
        live% 0
````

````
marker:


        live% 0
````

````
marker: live% 0
````

All the above examples for the translator program mean the same thing.

Therefore, you can choose any of the options presented.

#### Many tags for one operation

This form of recording is also possible:

````
marker:

label:
        live% 0
````

This means that both the marker and the label indicate the same operation.

#### No operation

Or a situation may arise when the label does not have an operation to which it could indicate:

````
marker:
# End of file
````

In this case, the label indicates the place immediately after the champion’s executable code.

The main thing is that at the end of the line on which it is located, there is `\ n`. Otherwise, the compiler will report an error.

### Operations and their arguments

Assembly language has a specific set of 16 operations. Each of which takes from one to three arguments.

Information about the name of the operation, its code, as well as about the arguments that it takes, is given in the file `op.c` provided by the task.

Transaction Code | Transaction Name | Argument # 1 | Argument # 2 | Argument # 3
:-----:|:-----:|:-----:|:-----:|:-----:	
1 | `live` |` T_DIR` | - | -
2 | `ld` |` T_DIR` / `T_IND` |` T_REG` | -
3 | `st` |` T_REG` | `T_REG` /` T_IND` | -
4 | `add` |` T_REG` | `T_REG` |` T_REG`
5 | `sub` |` T_REG` | `T_REG` |` T_REG`
6 | `and` |` T_REG` / `T_DIR` /` T_IND` | `T_REG` /` T_DIR` / `T_IND` |` T_REG`
7 | `or` |` T_REG` / `T_DIR` /` T_IND` | `T_REG` /` T_DIR` / `T_IND` |` T_REG`
8 | `xor` |` T_REG` / `T_DIR` /` T_IND` | `T_REG` /` T_DIR` / `T_IND` |` T_REG`
9 | `zjmp` |` T_DIR` | - | -
10 | `ldi` |` T_REG` / `T_DIR` /` T_IND` | `T_REG` /` T_DIR` | `T_REG`
11 | `sti` |` T_REG` | `T_REG` /` T_DIR` / `T_IND` |` T_REG` / `T_DIR`
12 | `fork` |` T_DIR` | - | -
13 | `lld` |` T_DIR` / `T_IND` |` T_REG` | -
14 | `lldi` |` T_REG` / `T_DIR` /` T_IND` | `T_REG` /` T_DIR` | `T_REG`
15 | `lfork` |` T_DIR` | - | -
16 | `aff` |` T_REG` | - | -

Understanding the role of each operation and how it interprets arguments of different types is the most important task for understanding the basics of the Corewar project.

# Operations and their arguments

## Arguments

Each argument corresponds to one of three types:

### 1. Register - Registry - `T_REG`

Register is such a variable where we can store any data. The size of this variable in octets is indicated in the constant `REG_SIZE`, which in the sample file` op.h` is initialized with the value `4`.

> An octet in computer science-eight binary digits. In Russian, an octet is usually called a byte.

Source: [Octet (computer science) - Wikipedia] (https://ru.wikipedia.org/wiki/Octet_ (computer science))

The number of registers is limited by the number specified in the constant `REG_NUMBER`. In the example, `16`.

That is, the registers available to us are `r1`,` r2`, `r3` ...` r16`.

> ** Register Values ​​**
>
> During virtual machine startup, all registers except `r1` will be initialized to zeros.
>
> In `r1` will be recorded the number of the champion player. Only with a minus sign.
>
> This number is unique within the game and needs the operation `live` to inform that a particular player is alive.
>
> That is, the carriage, which will be placed at the beginning of the player’s code under the number `2`, will receive the value of` r1` equal to `-2`.
>
> If the operation `live` is performed with the argument` -2`, the virtual machine will consider that this player is alive:
>
> ````
> live% -2
> ````

### 2. Direct - Direct - `T_DIR`

The direct argument consists of two parts: the character that is specified in the constant `DIRECT_CHAR` (`% `) + a number or label that represents ** the direct value **.

In the case of a label, then the symbol from the variable `LABEL_CHAR` (`: `) must also be indicated before its name:

````
sti r1,%: marker,% 1
````

> ** What is direct and indirect meaning? **
>
> To understand the difference between direct and indirect value, it is worth considering one very simple example.
>
> Imagine that we have the number `5`. In its direct meaning, it represents itself. That is, the number `5` is the number` 5`.
>
> But in an indirect sense, this is not a number, but a relative address that points to 5 bytes in advance.

> ** Label in direct and indirect meaning **
>
> If everything is clear with numbers in the direct and indirect sense, then what about the labels? What is the difference?
>
> Everything is quite simple. As we know, these operations will be performed by a virtual machine. And for her it is important what argument was received. Direct or indirect?
>
> But the labels simply will not reach the virtual machine. At the stage of translation into bytecode, they will all be replaced by their numerical equivalents.
>
> Therefore, the labels are the same numbers. Only recorded in another form
>
> The process of replacing labels with numbers is described in the chapter “Why do we need labels?”.

### 3. Indirect - Indirect - `T_IND`

An argument of this type can be either a number or a label that represents ** an indirect value **.

If a number is used as an argument of type `T_IND`, then no additional characters are needed:

````
ld 5, r7
````

If the label is such an argument, then the symbol from the variable `LABEL_CHAR` (`: `) must be indicated before its name:

````
ld: label, r7
````

## Separator

In order to separate one argument from another within one operation, the assembler uses a special delimiter character. It is determined by the preprocessor constant `SEPARATOR_CHAR` and in the example file` op.h` it is the symbol `,`:

````
ld 21, r7
````

## Operations

### Operation `live`

Transaction Code | Transaction Name | Argument # 1 | Argument # 2 | Argument # 3
:-----:|:-----:|:-----:|:-----:|:-----:
1 | `live` |` T_DIR` | - | -

**Description**

The `live` operation has two functions:

1. She counts that ** carriage **, which performs the `live` operation, is alive.

2. If the number specified as an argument to the operation `live` matches the number of the player, then it will consider that the player is alive. For example, if the argument value is `-2`, then the player with the number` 2` is alive.

> ** What is a carriage? **
>
> A detailed explanation of this term will be given in the [Virtual Machine] section (Virtual-machine), since the carriage refers specifically to this part of the Corewar project.
>
> But since basic knowledge of this term is a prerequisite for understanding the operation of operations, we will briefly consider what it is.
>
> A carriage is a process that performs the operation on which it stands.
>
> Suppose we run a virtual machine with three champion players who have to fight for the victory.
>
> So, the executable codes of the champions will be placed in the memory of the virtual machine. And a carriage will be placed at the beginning of each of the memory sections.
>
> 3 champions. 3 sections of memory with executable codes placed on them. 3 carriages.
>
> Each carriage contains several important elements:
>
> * `PC` (Program Counter)
>
> A variable that contains the caret position.
>
> * Registers
>
> The same registers, the number of which is determined by the constant `REG_NUMBER`.
>
> * `Carry` flag
>
> A special variable that affects the operation of the `zjmp` function and can take one of two values:` 1` or `0` (` true` or `false`).
>
> * The number of the cycle in which the `live` operation was last performed by this carriage
>
> This information is needed to determine if the carriage is alive.
>
> In fact, the carriage contains a lot more elements, but they will be considered later.

### Operation `ld`

Transaction Code | Transaction Name | Argument # 1 | Argument # 2 | Argument # 3
:-----:|:-----:|:-----:|:-----:|:-----:
2 | `ld` |` T_DIR` / `T_IND` |` T_REG` | -

**Description**

The task of this operation is to load the value into the register. But its behavior differs depending on the type of the first argument:

* Argument # 1 - `T_DIR`

If the type of the first argument is `T_DIR`, then the number passed as an argument will be taken" as is ".

Objectives of the operation:

1. Write the resulting number in the register, which was passed as the second argument.

2. If the number `0` is written in the register, then set the value of` carry` to `1`. If a non-zero value was written, set `carry` to` 0`.

* Argument # 1 - `T_IND`

If the type of the first argument is `T_IND`, then in this case the number is the address.

If an argument of this type is received, it is truncated modulo - `<FIRST_ARGMENT>% IDX_MOD`.

> ** What is `IDX_MOD`? **
>
> `IDX_MOD` is another constant from the file` op.h`. Its value is determined using the expression `(MEM_SIZE / 8)`, where `MEM_SIZE` defines the amount of memory in bytes. In a virtual machine in a memory area the size of `MEM_SIZE` and the champions will fight.
>
> So why do we need the `IDX_MOD` constant? It is needed so that the carriage could not jump in memory for too long distances. In the sample file, the constant `MEM_SIZE` was initialized with the value` (4 * 1024) `. Therefore, the value of `IDX_MOD` in this case corresponds to` 512`.
>
> It turns out that the carriage will not be able to move further than 512 bytes in one jump.

After an argument of type `T_IND` has been truncated modulo, the resulting value is used as a relative address - how many bytes forward or backward relative to the current location of the carriage is the position we need.

The task of operation `ld`:

1. Define the address - current position + `<FIRST_ARGUMENT>% IDX_MOD`.

2. From the received address, ** 4 bytes ** must be read.

3. Write the read number to the register that was passed as the second parameter.

4. If the number `0` is written in the register, then set the value of` carry` to `1`. If a non-zero value was written, then set `carry` to` 0`.

> ** Why are we reading exactly 4 bytes? **
>
> As we know, the size of each register is 4 bytes. More precisely, the number of bytes that is defined in the file `op.h` by the constant` REG_SIZE`.
>
> The size of the argument of type `T_DIR` is defined in the same file:
>
> ````
> # define REG_SIZE 4
> # define DIR_SIZE REG_SIZE
> ````
>
> And it also makes 4 bytes.
>
> We go to the address that is specified with an argument of type `T_IND` to read the value. Count the number "as it is." That is, get a number like `T_DIR`. And this is the very number we must write in the register. In order for the record to be successful and the read number fit in the register, the size of this number and the size of the register must be compatible.
>
> Also during the analysis of the following operations, it will become known that we can not only read the value and write it to the register, but also carry out the opposite action-unload the value from the register to the address.
>
> Therefore, the dimensions of the number and register must be compatible in both directions. In this case, the only possible solution is to make the number of bytes that we read (or write to) equal to the number of bytes that we can store in the register.
>
> In general, we read as many bytes as the register can accommodate.

### Operation `st`

Transaction Code | Transaction Name | Argument # 1 | Argument # 2 | Argument # 3
:-----:|:-----:|:-----:|:-----:|:-----:
3 | `st` |` T_REG` | `T_REG` /` T_IND` | -

**Description**

This operation writes a value from the register that was passed as the first parameter. But where this operation writes it depends on the type of the second argument:

* Argument # 2 - `T_REG`

If the second argument matches the type `T_REG`, then the value is written to the register.

For example, in this case, the value from register number 7 is written to register with number 11:

````
st r7, r11
````

* Argument # 2 - `T_IND`

As we recall arguments like `T_IND` this is about relative addresses. Therefore, in this case, the operation procedure of the operation `st` is as follows:

1. Truncate the value of the second argument modulo `IDX_MOD`.

2. Define the address - current position + `<SECOND_ARGUMENT>% IDX_MOD`

3. Write the value from the register, which was transferred as the first argument, into memory at the received address.

### operation `add`

Transaction Code | Transaction Name | Argument # 1 | Argument # 2 | Argument # 3
:-----:|:-----:|:-----:|:-----:|:-----:
4 | `add` |` T_REG` | `T_REG` |` T_REG`

**Description**

Fortunately, in this operation, all arguments are of the same type. Therefore, everything is simple with her.

The task of the add operation:

1. Sum the value from the register that was passed as the first argument, with the value of the register that was passed as the second argument.

2. Write the result to the register, which was passed as the third argument.

3. If the received amount, which we recorded in the third argument, was equal to zero, then set `carry` to` 1`. And if the sum was not zero - in `0`.

### Operation `sub`

Transaction Code | Transaction Name | Argument # 1 | Argument # 2 | Argument # 3
:-----:|:-----:|:-----:|:-----:|:-----:
5 | `sub` |` T_REG` | `T_REG` |` T_REG`

**Description**

There is also no ambiguity about the arguments in this operation.

Her tasks:

1. From the value of the register passed as the first argument, subtract the value of the register that was passed as the second argument.

2. The resulting result is written in the register, which was passed as the third argument.

3. If the recorded result was equal to zero, then make the value of `carry` equal to` 1`. If the result was not zero, then set it to `0`.

### Operation `and`

Transaction Code | Transaction Name | Argument # 1 | Argument # 2 | Argument # 3
:-----:|:-----:|:-----:|:-----:|:-----:
6 | `and` |` T_REG` / `T_DIR` /` T_IND` | `T_REG` /` T_DIR` / `T_IND` |` T_REG`

**Description**

`and` performs a bitwise AND operation for the values ​​of the first two arguments and writes the result to the register passed as the third argument.

If the recorded result was equal to zero, then the value of `carry` must be set equal to` 1`. If the result was not zero, then - equal to `0`.

Since the first and second arguments can be one of three types, we will consider how to get the value of each of them:

* Argument # 1 / Argument # 2 - `T_REG`

In this case, the value is taken from the register passed as an argument.

* Argument # 1 / Argument # 2 - `T_DIR`

In this case, the numerical value passed as an argument is used.

* Argument # 1 / Argument # 2 - `T_IND`

If the argument type is `T_IND`, then it is necessary to set the address from which 4 bytes will be read.

The address is defined as follows - current position + `<ARGUMENT>% IDX_MOD`.

The 4-byte number read at this address will be the required value.

### Operation `or`

Transaction Code | Transaction Name | Argument # 1 | Argument # 2 | Argument # 3
:-----:|:-----:|:-----:|:-----:|:-----:
7 | `or` |` T_REG` / `T_DIR` /` T_IND` | `T_REG` /` T_DIR` / `T_IND` |` T_REG`

**Description**

At its core, this operation is completely analogous to the `and` operation. Only in this case, "bitwise AND" is replaced by ** "bitwise OR" **.

### Operation `xor`

Transaction Code | Transaction Name | Argument # 1 | Argument # 2 | Argument # 3
:-----:|:-----:|:-----:|:-----:|:-----:
8 | `xor` |` T_REG` / `T_DIR` /` T_IND` | `T_REG` /` T_DIR` / `T_IND` |` T_REG`

**Description**

At its core, this operation is completely analogous to the `and` operation. Only in this case, "bitwise AND" is replaced by ** "bitwise exclusive OR" **.

> **How does the bitwise exclusive OR (XOR) work?**
>
> A | B | A ^ B
>:-----:|:-----:|:-----:
> 0 | 0 | 0
> 0 | 1 | 1
> 1 | 0 | 1
> 1 | 1 | 0

### Operation `zjmp`

Transaction Code | Transaction Name | Argument # 1 | Argument # 2 | Argument # 3
:-----:|:-----:|:-----:|:-----:|:-----:
9 | `zjmp` |` T_DIR` | - | -

**Description**

This is the very function whose operation is affected by the value of the `carry` flag.

If it is equal to `1`, then the function updates the value of` PC` to the address - current position + `<FIRST_ARGMENT>% IDX_MOD`.

That is, `zjmp` sets where the carriage should move to perform the next operation. This allows us to jump in memory to the desired position, and not to do everything in order.

If the `carry` value is zero, no movement is performed.

### Operation `ldi`

Transaction Code | Transaction Name | Argument # 1 | Argument # 2 | Argument # 3
:-----:|:-----:|:-----:|:-----:|:-----:
10 | `ldi` |` T_REG` / `T_DIR` /` T_IND` | `T_REG` /` T_DIR` | `T_REG`

**Description**

This operation writes the value to the register, which was passed to it as the third parameter. The value it writes is 4 bytes. She reads these 4 bytes at the address, which is formed according to the following principle: current position + `(<FIRST_ARGUE_VALUE> + <SECOND_ARGUMENT_VALUE>)% IDX_MOD`.

Since the operation can take different types of the first and second arguments, consider the way to get the value for each type:

* Argument # 1 / Argument # 2 - `T_REG`

The value is contained in the register that was passed as a parameter.

* Argument # 1 / Argument # 2 - `T_DIR`

In this case, the argument already contains its meaning.

* Argument # 1 - `T_IND`

To get the value of this argument, you need to read 4 bytes at the address - current position + `<FIRST_ARGMENT>% IDX_MOD`.

### Operation `sti`

Transaction Code | Transaction Name | Argument # 1 | Argument # 2 | Argument # 3
:-----:|:-----:|:-----:|:-----:|:-----:	
11 | `sti` |` T_REG` | `T_REG` /` T_DIR` / `T_IND` |` T_REG` / `T_DIR`

**Description**

This operation writes the value of the register passed as the first parameter to the address - current position + `(<SECOND_ARGMENT_VALUE> + <THIRD_ARGMENT_VALUE>)% IDX_MOD`.

How to get a value for each type of argument is described above.

### operation `fork`

Transaction Code | Transaction Name | Argument # 1 | Argument # 2 | Argument # 3
:-----:|:-----:|:-----:|:-----:|:-----:
12 | `fork` |` T_DIR` | - | -

**Description**

The fork operation makes a copy of the carriage. And this copy is placed at the address `<FIRST_ARGUMENT>% IDX_MOD`.

> ** What data is being copied? **
>
> * Values ​​of all registers
>
> * The value of `carry`
>
> * The number of the cycle in which the last operation `live`
>
> * And something else, but more on that later.

### Operation `lld`

Transaction Code | Transaction Name | Argument # 1 | Argument # 2 | Argument # 3
:-----:|:-----:|:-----:|:-----:|:-----:
13 | `lld` |` T_DIR` / `T_IND` |` T_REG` | -

**Description**

This operation behaves in much the same way as the `ld` operation. That is, it writes the value obtained from the first argument to the register passed as the second argument.

The only difference between the two operations is the use of modulus truncation.

If the first argument is of type `T_IND`, then in this operation we will read 4 bytes of the value at the address - current position +` <FIRST_ARGMENT> `. ** Without applying truncation modulo **.

> ** Problems of the original virtual machine **
>
> The original `corewar` virtual machine, unfortunately, does not work correctly. And it reads 2 bytes, not 4. Perhaps a similar bug is explained by the same lines as the problems in the provided files:
>
quoted1>> ... we might have mistaken a bottle of water for a bottle of vodka.

For an argument of type `T_DIR` nothing changes.

### Operation `lldi`

Transaction Code | Transaction Name | Argument # 1 | Argument # 2 | Argument # 3
:-----:|:-----:|:-----:|:-----:|:-----:
14 | `lldi` |` T_REG` / `T_DIR` /` T_IND` | `T_REG` /` T_DIR` | `T_REG`

**Description**

At its core, this operation is similar to the `ldi` operation.

She writes the value to the register, which was passed to her as the third parameter. The value that this operation writes is 4 bytes read.

They are read at the address, which is formed according to the following principle: current position + `(<VALUE_FIRST_argument> + <VALUE_THE SECOND_argument>)`.

Unlike the `ldi` operation, in this case, when forming the address, it is not necessary to truncate modulo` IDX_MOD`.

> ** For arguments like `T_IND` everything remains as before **
>
> If we get an argument of type `T_IND` as the first or second argument, then we still read 4 bytes of the value at the address - current position +` <ARGUMENT>% IDX_MOD`. Here truncation modulo is preserved.

### Operation `lfork`

Transaction Code | Transaction Name | Argument # 1 | Argument # 2 | Argument # 3
:-----:|:-----:|:-----:|:-----:|:-----:
15 | `lfork` |` T_DIR` | - | -

**Description**

At its core, this operation is similar to the `fork` operation.

Except for the fact that a new carriage in this case is created at the address - current position + `<FIRST_ARGUMENT>`. In the `lfork` operation, modulo truncation is not necessary.

### Operation `aff`

Transaction Code | Transaction Name | Argument # 1 | Argument # 2 | Argument # 3
:-----:|:-----:|:-----:|:-----:|:-----:
16 | `aff` |` T_REG` | - | -

**Description**

This operation takes a value from a register that was passed as a single argument. Converts it to type `char`. And displays as an ASCII character.

> In the task text, the operation of the aff operation is described by the following lines:
>
>> ** aff **: The opcode is `10` in the hexadecimal. There is an argument’s coding byte, even if it’s a bit silly because there is only 1 argument that is a registry, which is a registry, and its content is interpreted by the character’s ASCII value to display on the standard output. The code is modulo `256`.
>
> But in fact, there is no need to perform additional truncation modulo `256`.
>
> After all, the result of these two calculations will be identical:
>
> ````
> (char) (value% 256)
> ````
>
> ````
> (char) (value)
> ````

> ** Display mode of `aff` output in the original` corewar` **
>
> In the original `corewar` virtual machine, the display mode of the output of the` aff` operation is off by default. To enable it, use the `-a` flag.

### Updated operation table

Code | Name | Argument # 1 | Argument # 2 | Argument # 3 | Modifies `carry` | Description
:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:
1 | `live` |` T_DIR` | - | - | No | alive
2|`ld`|`T_DIR` / `T_IND`|`T_REG`|—|Да|load
3|`st`|`T_REG`|`T_REG` / `T_IND`|—|Нет|store
4|`add`|`T_REG`|`T_REG`|`T_REG`|Да|addition
5|`sub`|`T_REG`|`T_REG`|`T_REG`|Да|subtraction
6|`and`|`T_REG` / `T_DIR` / `T_IND`|`T_REG` / `T_DIR` / `T_IND`|`T_REG`|Да|bitwise AND (`&`)
7|`or`|`T_REG` / `T_DIR` / `T_IND`|`T_REG` / `T_DIR` / `T_IND`|`T_REG`|Да|bitwise OR (`\|`)
8|`xor`|`T_REG` / `T_DIR` / `T_IND`|`T_REG` / `T_DIR` / `T_IND`|`T_REG`|Да|bitwise XOR (`^`)
9|`zjmp`|`T_DIR`|—|—|Нет|jump if non-zero
10|`ldi`|`T_REG` / `T_DIR` / `T_IND`|`T_REG` / `T_DIR`|`T_REG`|Нет|load index
11|`sti`|`T_REG`|`T_REG` / `T_DIR` / `T_IND`|`T_REG` / `T_DIR`|Нет|store index
12|`fork`|`T_DIR`|—|—|Нет|fork
13|`lld`|`T_DIR` / `T_IND`|`T_REG`|—|Да|long load
14|`lldi`|`T_REG` / `T_DIR` / `T_IND`|`T_REG` / `T_DIR`|`T_REG`|Да|long load index
15|`lfork`|`T_DIR`|—|—|Нет|long fork
16|`aff`|`T_REG`|—|—|Нет|aff

### Loops until execution

But that's not all you need to know about operations.

There is another important parameter - loops before execution.

This is the number of cycles that the carriage must wait before starting an operation.

As an example, being on the `fork` operation, she will wait for the next 800 cycles. And for operation `ld`, the wait is only 5 cycles.

This parameter was introduced to create game mechanics in which the most effective and useful functions have the highest cost.

Code | Name | Loops Before Execution
:-----:|:-----:|:-----:
1|`live`|10
2|`ld`|5
3|`st`|5
4|`add`|10
5|`sub`|10
6|`and`|6
7|`or`|6
8|`xor`|6
9|`zjmp`|20
10|`ldi`|25
11|`sti`|25
12|`fork`|800
13|`lld`|10
14|`lldi`|50
15|`lfork`|1000
16|`aff`|2

[Complete operations table] (https://docs.google.com/spreadsheets/d/1xalyQbjJz6bk3hyRuvQ8e4E3J3_eAX5hrqwyp1IRrmw/edit#gid=0) can be viewed on the Google Sheets service.