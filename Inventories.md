# How to Use _Slate_ Inventories

The inventory system in _Slate_ makes it easy to transfer items between inventories. Below is a guide to properly using the inventories and obtaining the items critical to the gameplay.

## Inventory Selection

### Opening an Inventory

An inventory can be opened in various ways

1. Upon entering a room, the room's "floor" inventory will automatically opened.

2. User can use the [open command](https://github.com/Java-prog-class-2019/slate/wiki/Commands#open) to open any available inventories within the current room.

3. User can also use `OPEN POCKETS` to open the player's inventory, to view their current items.

### Retrieving a List of an Inventory's Contents

To list the items in the current active inventory, the user can simply call the [search command](https://github.com/Java-prog-class-2019/slate/wiki/Commands#search).

### Closing an Inventory

To close the currently open inventory, as long as it is not the room's "floor", the user can simply use the [close command](https://github.com/Java-prog-class-2019/slate/wiki/Commands#close).

## Types of Inventories

### Room Floors

The base inventories of rooms, or "floors", act as a container for _loose items_, or items that are intended to be the most easily seen by the player. The items on the floor are likely to be of very low value.

### Player's "Pockets"

The player's inventory, or "pockets", is a container that stores the player's currently held items.

### Unsecured Containers

Unsecured containers are not locked and therefore are easily accessible  by the player. They may contain items, and the items they contain will be of _lesser_ value than those in locked containers.

### Locked Containers

Locked containers are containers that are not easily accessible to the player, and so must be unlocked using **keys**. Although their contents are generally more valuable, unlocking these potentially prolongs gameplay, as the user must therefore collect more keys for the end of the game.

# Inventory Design Notes


To keep items organized both in game, and in the code, _Slate_ has a modular inventory management system. 


## Dealing with duplicate items
