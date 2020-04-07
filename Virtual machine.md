After receiving the Champions bytecode files, the virtual machine’s operating time comes.

# Launch

When starting the `corewar` program, we specify the` .cor` champions files that will take part in the battle as arguments:

`` ``
$ ./corewar batman.cor ant-man.cor iron_man.cor
`` ``

By the way, this does not have to be three different files with three different champions. We could start the virtual machine by specifying the same file in the parameters three times. For example, `batman.cor`.

The program is absolutely no difference. It distinguishes players not by their names, but by using unique numbers that they assign to each of them.

For her, three Batman's are `Player 1`,` Player 2` and `Player 3`.

The maximum number of champions who can simultaneously fight in memory is monitored by the constant `MAX_PLAYERS`. In the sample file, it is initialized with the value `4`.

That is, no more than 4 players can be loaded into the virtual machine at a time.

## Flag `-n`

The order of players, or rather the order of assigning identification numbers, can be changed using the `-n` flag.

In the original `corewar` virtual machine, support for this flag is not implemented, but according to the text of the task, it should be present in our program.

This flag assigns an identification number to the specified champion player. And for those players who did not receive such a number using the flag, the first of the unoccupied will be assigned:

> `-n number`
> sets the number of the next player. If non-existent, the player will have the next available number in the order of the parameters.

That is, if you run this command ...:

`` ``
$ ./corewar batman.cor -n 1 ant-man.cor iron_man.cor
`` ``

... Ant-Man becomes `Player 1`, Batman -` Player 2`, and Iron Man - `Player 3`.

The only thing to watch out for in this case is the number that appears after the `-n`. It must be greater than or equal to `1`, but not exceed the total number of players who take part in the battle.

Also, this number must be unique within the battle, so several players cannot have the same number.

# Validation

The virtual machine reads the received champions bytecode files and checks for the presence of a magic header, whether the specified code size matches the real one, and so on.

By the way, if the translator program did not attach importance to the maximum size of the executable code, then for the virtual machine this parameter has a value and cannot exceed 682 bytes:

`` ``
# define MEM_SIZE (4 * 1024)
// ...
# define CHAMP_MAX_SIZE (MEM_SIZE / 6)
`` ``

The virtual machine does not have a minimum limit on the size of executable code, so it may be completely absent.

After processing the received data about each of the players, the virtual machine should know the following:

* unique identification number
* champion name
* champion comment
* size of executable code in bytes
* executable code

# Arena initialization

After the program is convinced that everything is fine with the provided files of the players, it is necessary to initialize the arena, where the champions executable codes will be placed.

The size of the arena in bytes is determined by the constant `MEM_SIZE`, the value of which in the example is` 4096`.

To understand where the executable code of a particular player will be located, it is necessary to divide the total amount of memory by the number of participants in the battle.

The result will be equal to the amount of memory in bytes, at the beginning of each of which will be located the executable code of the corresponding champion:

`` ``
4096/3 = 1365
`` ``

That is, the code of the first player will be located starting from the zero memory cell and beyond. The code of the second is from the 1365th cell. And the third - from the 2730th.

! [Placing players in mind] (https://github.com/VBrazhnik/Corewar/blob/master/wiki_resources/arena.svg)

## Organization of memory

The memory in the virtual machine is organized by the principle of a ring or loop. That is, the last cell follows the first.

And if the total amount of memory is 4096 cells, then the number of the first cell will be equal to `0`, and the last -` 4095`.

In the case of a cell with a number greater than `4095`, the remainder of the division modulo` 4096` will be taken as a valid number. Thus, out of memory limits.

## Game parameters

Also, before starting work, you need to set the value of the following variables:

* player who was last told that he was alive

It is with this variable that the winner of the battle will be announced. This variable is initialized with a pointer to the player with the highest identification number, and is updated in the `live` operation.

* the number of cycles that have passed since the beginning of the game
* the number of completed `live` operations for the last period, long in` cycles_to_die`
* `cycles_to_die` - the length of the period before validation

It is initialized with the value of the constant `CYCLES_TO_DIE`, which is equal to` 1536`.

* number of checks performed

What is verification and what is its role in the operation of a virtual machine will be discussed later.

# Carriage initialization

After the champions executable codes were placed in the arena, a carriage is placed at the beginning of each of them.

Inside it contains the following data:

* unique carriage number
* `carry`

A flag that some operations may modify. Initially, its value is `false`.

* The operation code on which the carriage stands.

Prior to the battle, the value of this variable was not set.

* the cycle in which the operation `live` was last performed
* the number of cycles remaining until the operation on which the carriage stands
* current carriage position
* the number of bytes that will need to be "crossed" to be in the next operation
* registers, the number of which is specified in the constant `REG_NUMBER`

> When the carriage is initialized, the values ​​of its registers are set at the beginning of the game. In `r1` will be recorded the identification number of the player on whose code is the carriage. Only with a minus sign. And all other registers will be initialized with zeros.

It is important to understand that the carriage does not work for a specific player.

It simply executes the code it appears on. Regardless of who it belongs to.

From the point of view of the visualizer provided, the carriage knows which player it came from. Therefore, if at the beginning of the game it was located on the executable code of the "green" player or if such a carriage gave birth to it, then it will also be written in green using the operations `st` /` sti`. Regardless of what color code it is on at the moment.

But from the point of view of the virtual machine, the only moment when the carriage and the player are somehow connected is the beginning of the game. At this moment, the player’s identification number is written in the first carriage register, only with a minus sign.

Further, during the execution of the `fork` or` lfork` operations, the values ​​of all the registers of the “newborn” carriage will be received from the parent carriage, and not the player.

## Carriage List

All carriages form a list. And it is precisely in the order in this list that they will be executed.

Adding new items to the list is done by pasting to the beginning. Therefore, before the start of the battle, the top will be a carriage, which is on the code of the last player (the player with the highest identification number):

`` ``
Cursor 3 (Player 3)
        |
        V
Cursor 2 (Player 2)
        |
        V
Cursor 1 (Player 1)
`` ``

On this, all the preparatory work can be considered completed.

# Representation of players

Before the battle of the received champion players must be announced:

`` ``
Introducing contestants ...
* Player 1, weighing 22 bytes, "Batman" ("This city needs me")!
* Player 2, weighing 12 bytes, "Ant-Man" ("So small")!
* Player 3, weighing 28 bytes, "Iron Man" ("Jarvis, check all systems!")!
`` ``

#Battle

## Battle Rules

One of the most important variables in a battle is the number of cycles that have passed since the start.

During each cycle, the entire list of carriages is scanned. And depending on the state of each of them, certain actions are performed - a new operation code is set, the number of cycles before execution is reduced, or the operation itself, on which the carriage stands, is performed.

** The battle continues as long as at least one living carriage remains. **

That is, the carriage can die or can someone kill it?

Yes, the carriage may die. This happens during an event such as ** check **.

### Verification

Checking occurs every `cycles_to_die` cycles while the value of` cycles_to_die` is greater than zero. And after its value becomes less than or equal to zero, the check begins to be carried out after each cycle.

During this check, carriages that are dead are removed from the list.

How to determine if a carriage is dead?

A carriage that performed the operation `live`` cycles_to_die` cycles back or more is considered dead.

Also, any carriage is considered dead if `cycles_to_die <= 0`.

In addition to deleting carriages during the check, the value of `cycles_to_die` is modified.

If the number of `live` ** operations performed during` cycles_to_die` ** is greater than or equal to ** `NBR_LIVE`, the value of` cycles_to_die` is reduced by `CYCLE_DELTA`.

The value of the `NBR_LIVE` constant in the provided file is` 21`, and the value of `CYCLE_DELTA` is` 50`.

If the number of `live` operations performed is less than the set limit, then the virtual machine simply remembers that the check was performed.

If the `MAX_CHECKS` of checks after the value of` cycles_to_die` does not change, then it will be forcibly reduced by the value of `CYCLE_DELTA`.

The value of `MAX_CHECKS` in the example file` op.h` is equal to `10`.

To better understand when a check occurs and what it changes, consider an example:

Loops | Number of operations `live` |` cycles_to_die` | Current number of checks
: -----: |: -----: |: -----: |: ----:
1536 | 5 | 1536 | 1
3072 | 193 | 1536 -> 1486 | 2
4558 | 537 | 1486 -> 1436 | 1
5994 | 1277 | 1436 -> 1386 | 1
7380 | 2314 | 1386 -> 1336 | 1
8716 | 3395 | 1336 -> 1286 | 1
... | ... | ... | ...

> The number of `live` operations is reset after each check, regardless of its results.

> "Current number of checks" includes the ongoing check.

It will also be useful to consider another possible scenario for the development of the battle. Only in this case we are only interested in the latest battle cycles:

Loops | Number of operations `live` |` cycles_to_die` | Current number of checks
: -----: |: -----: |: -----: |: ----:
... | ... | ... | ...
24244 | 41437 | 136 -> 86 | 1
24330 | 25843 | 86 -> 36 | 1
24366 | 10846 | 36 -> -14 | 1
24367 | 186 | -14 -> -64 | 1

> Such data can be obtained during the execution of the Jinx champion, which is located in the `vm_champs.tar` archive along the path` champs / championships / 2014 / rabid-on / `.

## Inside the loop

Now let's take a closer look at what happens inside the loop.

In each cycle, the virtual machine scans the list of carriages and performs the necessary actions on each of them:

### Sets the operation code

If during the last cycle the carriage moved, then it is necessary to establish on the code of what operation it is now.

> By the way, a variable storing the number of cycles until the operation is executed can indicate that the carriage was moving on the previous execution cycle. If its value is zero, then the movement took place and the carriage needs to set the code of the operation on which it now appeared.

> During the very first execution cycle, all carriages will receive operation code values ​​without exception. Since during initialization it is not installed.

To find out the operation code, it is necessary to read the byte on which the carriage is located.

If the received number corresponds to the code of the real operation, then it must be remembered.

You also need to set the value of a variable that stores the number of cycles until the operation is completed.

No other operation data (argument type code, arguments) need to be read and stored. They must be received at the time of the operation.

If you remember them earlier, the virtual machine will not work correctly. Indeed, during the waiting time, the corresponding cells in the memory can be overwritten with new values.

But if the read number does not fall into the range [`0x01`; `0x10`], that is, the received code indicates a non-existent operation? How to be in this situation?

In this case, it is necessary to remember the read code, and leave the value of the variable storing the number of cycles before execution equal to zero.

### Reduce the number of cycles before execution

If the number of cycles before execution, which the corresponding variable in the caret stores, is greater than zero, it must be reduced by 1.

> It is important that during the cycle all the checks and actions described are carried out strictly in the specified sequence.
>
> Since in one cycle the same carriage can receive a new operation code and set the number of cycles before its execution. And also reduce this amount by one.
>
> If there was an operation with only one wait cycle, then it would also be performed during this one cycle.

### Perform an operation

If the number of cycles before execution is zero, then it is time to perform the operation whose code the carriage stores.

If the stored code corresponds to an existing operation, then it is necessary to check the validity of the code containing the types of arguments.

If this code is correct and indicates that there is a register among the operation arguments, you must also verify that the register number is correct.

If all the necessary checks have been successfully completed, you need to perform the operation and move the carriage to the next position.

If the operation code is wrong, you just need to move the carriage to the next byte.

If everything is normal with the code itself, but the argument type code or the register number is incorrect, you must skip this operation together with the argument type code and the arguments themselves.

But if everything is easy with skipping the incorrect operation code, you just need to move to the next byte. With moving after the operation is completed, it is still transparent - the types of arguments are known, as well as their sizes. In the case of an incorrect argument type code, one important question arises: "How to skip operation arguments if the argument type code is incorrect?"

You need to skip the operation code, the type code of the arguments, as well as the arguments specified in the type code.

> That is why the sizes of the `T_DIR` arguments were indicated in the operation table even for those operations that do not accept such arguments.

Let's say our operation code is `0x04`:

Transaction Code | Transaction Name | Argument # 1 | Argument # 2 | Argument # 3
: -----: |: -----: |: -----: |: -----: |: -----:
4 | `add` |` T_REG` | `T_REG` |` T_REG`

But the value of the byte containing the argument types is `0xb6`:

Argument # 1 | Argument # 2 | Argument # 3 | -
: -----: |: -----: |: -----: |: -----:
`10` |` 11` | `01` |` 10`
`T_DIR` |` T_IND` | `T_REG` |` T_DIR`

Since this operation takes three arguments, we consider the values ​​of only the first three pairs of bits in the type code. The values ​​of the remaining pairs do not interest us.

After a short calculation, we find out that in this situation the following 9 bytes must be skipped: operation code (1 byte) + byte with types (1 byte) + Argument of type `T_DIR` (4 bytes) + Argument of type` T_IND` (2 bytes) + An argument of type `T_REG` (1 byte).

## Flag `-dump`

In general, this is all you need to know about the operation of the virtual machine. But there is another important flag that can stop the process of its implementation. This is the `-dump` flag.

The essence of his work is described in the text of the task in the following lines:

> `-dump nbr_cycles`
>
> at the end of `nbr_cycles` of executions, dump the memory on the standard output and quit the game. The memory must be dumped in the hexadecimal format with 32 octets per line.

An analogue of this flag is also present in the original virtual machine. Only under a different name - `-d`.

Both flags receive a loop number, after which it is necessary to display the memory status on the screen and stop the program `corewar`. But the display modes of the arena content for these two flags are slightly different.

The `-d` flag prints 64 octets in a row. And the `-dump` flag is only 32 octets.