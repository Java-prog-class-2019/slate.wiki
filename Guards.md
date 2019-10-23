# Guards in _Slate_

In _Slate_, your objective is to steal an artifact, and to do this requires you to evade detection by the facility's **guards**. There is a total of 4 guards around the map, and just one is enough to foil all of your plans.

## Guard Patrolling

Guards take a turn every time the user calls the [move command](https://github.com/Java-prog-class-2019/slate/wiki/commands/#move) or the [wait command](https://github.com/Java-prog-class-2019/slate/wiki/commands/#wait).

During their turns, guards operate on a system that has these rules:
* Guards will always remain in a room for one turn _before_ moving.
* Guards will never remain in a room for longer than 3 turns.
* Guards will have a 1/3 chance to move otherwise.

## Professional Strategy Guide: How to Avoid Guards

### Peek into rooms before entering.

Using the [peek command](https://github.com/Java-prog-class-2019/slate/wiki/commands/#peek), the user can look into a room to see the exact number of guards currently inside. Peeking also allows the user to detect _if_ any of the rooms neighboring the room have guards, but not _how many_.

### Avoid Moving Into Rooms With Guards Outside

Moving into a room when there are guards in neighboring rooms is risky, as the guards could move into the room just as you do. Either move into a different room, or [wait](https://github.com/Java-prog-class-2019/slate/wiki/commands/#wait) in the hope that the guards will move farther away.

### Get Away From Rooms with Guards

If you peek into a room, and find guards inside, panic! Go back the way you came, to safety, and wait there. Peek into the room you came from to make sure that the guards move away.