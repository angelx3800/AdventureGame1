# Adventure Game

This repository opens on `lesson-01`, the first project checkpoint. The capstone source code and tests are on [`lesson-10`](https://github.com/angelx3800/AdventureGame1/tree/lesson-10). The commands below clone that branch directly.

See the [Requirement Traceability Matrix (RTM.MD)](https://github.com/angelx3800/AdventureGame1/blob/lesson-10/RTM.MD) for implementation and test evidence.

## Clone, build, test, and run

Install the .NET 10 SDK, then run these commands in a terminal:

```sh
git clone --branch lesson-10 https://github.com/angelx3800/AdventureGame1.git
cd AdventureGame1
dotnet restore
dotnet build --no-restore
dotnet test --no-build
dotnet run --no-build --project src/AdventureGame
```

To publish a Release build for a computer with the .NET 10 runtime installed:

```sh
dotnet publish src/AdventureGame -c Release -o ./publish
dotnet ./publish/AdventureGame.dll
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

For more observed results, see [Lesson 10 Verification.md](https://github.com/angelx3800/AdventureGame1/blob/lesson-10/Lesson%2010%20Verification.md).
