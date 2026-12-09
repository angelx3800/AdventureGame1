# Adventure Game

## Build and run

From the repository root with the .NET 10 SDK installed:

```
dotnet build
dotnet test
dotnet run --project src/AdventureGame
```

## Demonstration routes

Each route starts in a fresh game. Commands are case-insensitive. Item use accepts an optional target in the form USE <item name> ON <target name>.

- Unlocked door. Try GO WEST from Entrance, then OPEN WOODEN DOOR, GO WEST, and GO EAST.
- Darkness. Enter Archive with GO EAST and GO NORTH. GO SOUTH is a safe retreat. In a fresh run, GO NORTH from the dark Archive triggers the Grue even though the passage exists.
- Victory. Follow the route below. The first GO EAST from Workshop wounds the player. Potion heals, Weapon clears the guarded exit, and TAKE TREASURE ends the game.

```
GO EAST
TAKE LAMP
USE LAMP
GO NORTH
TAKE IRON KEY
GO SOUTH
OPEN IRON DOOR
GO EAST
TAKE WEAPON
INTERACT LEVER
GO NORTH
GO EAST
TAKE POTION
USE POTION
USE WEAPON ON GOBLIN
GO EAST
TAKE CHEST KEY
OPEN TREASURE CHEST
TAKE TREASURE
```

For more observed results, see [Lesson 10 Verification.md](Lesson%2010%20Verification.md).
