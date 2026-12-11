# Adventure Game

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

### Switched-off Lamp in darkness

Start a fresh game and use the Spare Lamp to light Archive while you drop the
original Lamp, which starts switched off.

```
GO EAST
TAKE LAMP
TAKE SPARE LAMP
USE SPARE LAMP
GO NORTH
DROP LAMP
USE SPARE LAMP
```

The last command switches off the Spare Lamp and Archive falls dark. Enter
`TAKE LAMP` to demonstrate Grue defeat before the pickup. Restart the game,
repeat the setup, and enter `USE LAMP` to demonstrate Grue defeat before the
game checks whether you carry the dropped Lamp.

See [RTM.MD](RTM.MD#baseline-demonstration-coverage) for coverage of all six
baseline sections and [Lesson 10 Verification.md](Lesson%2010%20Verification.md)
for earlier verification results.
