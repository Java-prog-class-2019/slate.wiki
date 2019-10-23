_Slate_ is a game where the user interacts with the world through a command line. [Click here](language-parsing) to understand how the commands are processed, or click on any of the commands below to see usage information and more.

## Quick Tip:
Commands can be "chained" together in a single line using a double-ampersand (&&).

# Dialogue Commands

Dialogue commands are simple commands that return exactly what the user types. They are functionally useless, but are fun nonetheless.
<details><summary>Say</summary>
<p>

## Say

Summary:<br>
The **say** command allows the user to specify a message to be printed back to them, exactly as they input it.

Syntax:
```
SAY MESSAGE
```

Example:
```
>say hello
hello
```

Aliases:
* echo

***

</p>
</details>

<details><summary>Shout</summary>
<p>

## Shout

Summary:<br>
The **shout** command allows the user to specify a message to be printed back to them, but in ALL CAPS for dramatic effect.

Syntax:
```
SHOUT MESSAGE
```

Example:
```
>shout hello
HELLO
```

Aliases:
none

***

</p>
</details>

# Navigational Commands

These commands are used to navigate around the map. This is important, as the main objective of the game involves a great deal of moving.

<details><summary>Check Doors</summary>
<p>

## Check Doors

Summary:<br>
The **check doors** command allows the user to look around and view the possible pathways they can take from the current room.

Syntax:
```
CHECK DOORS
```

Example:
```
>check doors
I look around the room and see 1 door:
- Test room
```

Aliases:
* checkdoors
* df

***

</p>
</details>

<details><summary>Move</summary>
<p>

## Move

Summary:<br>
The **move** command allows the user to choose a room from available pathways and move into it. Upon moving, the user also receives a description of the room. Every guard has a chance to switch rooms when the player moves. This means even if a player uses the **peek** command and sees no one, there is a chance that the guard will enter while the player is moving.

Syntax:
```
MOVE ROOM_NAME
```

Example:
```
>move test room
I move into the Test room
This room may change dimensions randomly
```

Aliases:
* move to
* moveto
* go
* go to
* goto
* cd

***

</p>
</details>

# Inventory Commands

These commands are an integral part of the game, and are used by the player for interacting with the game's various containers and rooms.

<details><summary>Search</summary>
<p>

## Search

Summary:<br>
The **search** command allows the user to search the current inventory, which looks different in certain cases:
* can be used in room root, retrieving a list of all loose items and containers inside.
* can be used inside a container, retrieving a list of all items inside.
* can be used inside player's pockets,  retrieving a list of all items inside.

Syntax:
```
SEARCH
```

Example:
```
>search
After a quick search of the room, I find the following 1 item:
- Test Item x1
I find 1 container:
- Test Box
```

Aliases:
* ls

***

</p>
</details>

<details><summary>Open</summary>
<p>

## Open

Summary:<br>
The **open** command allows the user to open a container inside of a room. Opening a different container in the room while inside of a container will automatically close the active container and switch the player to the alternate container.

P.S. Opening "pockets" opens the player's inventory.

Syntax:
```
OPEN CONTAINER
```

Examples:
```
>open test box
I open up the Test Box
>open pockets
I open up my pockets
```

Aliases:
none

***

</p>
</details>

<details><summary>Close</summary>
<p>

## Close

Summary:<br>
The **close** command allows the user to close the currently open container, returning their focus to the root of the room. This also applies to the player's inventory, "pockets". However, you cannot close the root of the room.

Syntax:
```
CLOSE
```

Example:
```
>close
I close the Test Box
```

Aliases:
none

***

</p>
</details>

<details><summary>Take</summary>
<p>

## Take

Summary:<br>
The **take** command allows the user to retrieve an optionally specified amount of an item from the current open container or room. If no quantity is specified, one item is taken by default. If the desired quantity is greater than the number of the specified item in the container, or the pockets become full, the maximum possible number will be taken instead.

Syntax:
```
TAKE NUMBER? ITEM_NAME
```

Example (container has 4 test items):
```
>take 3 test item
I take 3 test item.
>take 2 test item
There isn't enough of these, so I take 1 instead.
```

Aliases:
* pick up
* pickup

***

</p>
</details>

<details><summary>Leave</summary>
<p>

## Leave

Summary:<br>
The **leave** command allows the user to deposit an optionally specified amount of an item from the pockets into the current open container or room. If no quantity is specified, one item is taken by default. If the desired quantity is greater than the number of the specified item in the pockets, or the container becomes full, the maximum possible number will be deposited instead.

Syntax:
```
LEAVE NUMBER? ITEM_NAME
```

Example (pockets have 4 test items):
```
>leave 3 test item
I leave 3 test item.
>leave 2 test item
I don't have enough of these, so I leave 1 instead.
```

Aliases:
* put
* drop

***

</p>
</details>

# Strategic Commands

These commands are used by the player in order to avoid conflict with the guards, which will result in capture.

<details><summary>Peek</summary>
<p>

## Peek

Summary:<br>
The **peek** command allows the user to take a glance inside a room, receiving a quick info snippet, as well as the number of guards currently in the room.

Syntax:
```
PEEK ROOM_NAME
```

Example:
```
>peek test room
Looks odd...
There is 1 guard in there!
```

Aliases:
* check

***

</p>
</details>

<details><summary>Wait</summary>
<p>

## Wait

Summary:<br>
The **wait** command allows the user to strategically stay put in the current room, in hopes that a guard will move elsewhere. This is a risky move, especially if the guard is in a neighboring room. Waiting triggers a chance for the guards to move.

Syntax:
```
WAIT
```

Example:
```
>wait
I'll wait here for now...
```

Aliases:
* stay

***

</p>
</details>

# Übermensch Commands

These are basically the game control commands that don't fit in any other category. They are unique and important.

<details><summary>Help</summary>
<p>

## Help

Summary:<br>
The **help** command allows the user to see a list of commands and their usages, which is good for reference if the user forgets a command.

Syntax:
```
HELP
```

Example:
```
>help
HUMAN BRAIN USER MANUAL:
----------------
Help: You typed a command in wrong, didn't you?
Usage: HELP
//etc...
```

Aliases:
none

***

</p>
</details>

<details><summary>Quit</summary>
<p>

## Quit

Summary:<br>
The **quit** command allows the user to terminate the program immediately.

Syntax:
```
QUIT
```

Example:
```
>quit
You are a terrible person.
```

Aliases:
* exit
* experience die

***

</p>
</details>

### SECRET COMMAND
Psst... kid. Try typing:<br>
`super long secret command designed to demonstrate the ease by which one can create an aliasable command of any length`
 What could go wrong?