# Adventure Game Requirement Traceability Matrix

This matrix maps references found in the course lesson guides and the [Lesson 10 verification report](Lesson%2010%20Verification.md) to the final implementation. Test files are in [AdventureGame.Tests](tests/AdventureGame.Tests). Lesson 10 records 98 passing tests. Compare this matrix against the official GDD before submission to confirm the exact scope, missing references, and demonstration order.

| GDD reference | Behavior | Implementation | Verification evidence |
| --- | --- | --- | --- |
| AGB-FR-001 | Connect rooms in a dungeon graph | `Program.Main`, `Room.Connect` | `RoomTests`, `RoomConnectionTests` |
| AGB-FR-002 | Display the current room and its visible contents | `Program.ShowRoom`, `LookCommand`, `GoCommand` | `DoorTests.RoomDisplay_ShowsDoorButConcealsUnlitArchive`, `GrueCommandTests` |
| AGB-FR-003 | Move through an available passage | `GoCommand`, `Player.TryMove` | `PlayerTests` round trip, `GrueCommandTests.Door_UnlockAndRoundTrip_PreserveKeyAndDoorState` |
| AGB-FR-004 | Reject invalid or blocked movement without relocating the player | `Player.TryMove` | `PlayerTests` missing exit and unsupported direction, `DoorTests.TryMove_RejectsClosedDoorWithoutChangingReturnDirection` |
| AGB-FR-005 | Conceal room details in unlit darkness and show them when illuminated | `Program.ShowRoom`, `Program.HasLight` | `DarknessStateTests`, `LampTests`, `TreasureChestTests.Chest_IsHiddenInUnlitRoomAndDoesNotEnterItemCollection` |
| AGB-FR-006 | Interrupt unsafe actions in darkness and allow the entry-route retreat or carried Lamp reactivation | Grue check in `Program.Main`, `Player.ReturnDirection` | `GrueCommandTests` covers unsafe input, malformed commands, retreat, alternate exit, and Lamp reactivation |
| AGB-FR-007 | Toggle the Lamp and retain illumination while it is active in the room | `Lamp.TryUse`, `Program.HasLight` | `LampTests` active drop and switch-off, `GrueCommandTests` reactivation |
| AGB-FR-008 | Store and display multiple collectible items in one room | `Room.PlaceItem`, `Room.Items`, `Program.ShowRoom` | `ItemTests` collection checks, Gallery in the demonstration |
| AGB-FR-009 | Take a collectible from the current room | `TakeCommand`, `Player.TryTake` | `TakeTests` transfer and rejection, `TreasureChestTests` |
| AGB-FR-010 | Carry and display several items | `Player.Inventory`, `InventoryCommand`, `Program.ShowInventory` | `TakeTests.TryTake_CarriesOriginalItemsFromDifferentRooms`, console inventory checks |
| AGB-FR-011 | Drop an item in the current room | `DropCommand`, `Player.TryDrop` | `TakeTests.TryDrop_PersistsThroughTravelAndCanBeRetaken` |
| AGB-FR-012 | Use an item carried by the player | `UseCommand`, `Player.FindItem` | `ItemUseTests` for carried and uncarried items |
| AGB-FR-013 | Apply item-specific effects and report unsupported use | `Item.TryUse` and overrides in `Lamp`, `Potion`, and `Weapon` | `ItemUseTests` for overrides, default behavior, healing, and combat |
| AGB-FR-014–016 | Open local doors or containers and enforce their key rules | `OpenCommand`, `IOpenable`, `Door`, `TreasureChest` | `DoorTests`, `TreasureChestTests`, Lesson 10 key checks |
| AGB-FR-020 | Clear the guarded passage with the Weapon | `Weapon.TryUse`, `Goblin`, `Player.TryMove` | `ItemUseTests.Weapon_DefeatsLocalGoblinAndUnblocksInheritedMovement` |
| AGB-FR-021 | Start with the Treasure in a locked chest | `Program.Main`, `TreasureChest`, `Room.PlaceChest` | `TreasureChestTests.Chest_BeginsLockedWithContainedTreasureAndRejectsLookalikeKey` |
| AGB-FR-022 | Release the same Treasure exactly once when opening the chest | `TreasureChest.TryOpen`, `Room.PlaceItem` | `TreasureChestTests.Chest_OpeningReleasesSameItemOnceAndTakeMovesItToPlayer` |
| AGB-FR-023 | End the game in victory when the designated Treasure is taken | `Program.Main`, `Player.Carries` | `GrueCommandTests` covers victory and opening without taking, `TreasureChestTests` checks object identity |
| AGB-FR-024 | End the game after a fatal encounter | `Program.Main`, `Player.Defeat`, `Goblin` | `GrueCommandTests` covers fatal Grue and Goblin encounters |
| AGB-FR-025 | Allow the player to quit the session | QUIT handling in `Program.Main` | `InputTests.NormalizeInput_NullStillMapsToQuit`, Lesson 10 manual QUIT |
| AGB-RULE-001–003 | Preserve item identities, transfers, and world state | Room contents, player inventory, `TreasureChest` | `ItemTests`, `TakeTests`, `TreasureChestTests` |
| AGB-RULE-004–005 | Dispatch supported actions to local objects and report unsupported operations | `UseCommand`, `IOpenable`, `IInteractable` | `ItemUseTests`, `TreasureChestTests`, `InteractableTests` |
| AGB-NFR-001–003 | Provide a text interface, normalize input, and explain command outcomes | `Program.Main`, `Program.NormalizeInput`, `ICommand.HasValidArguments` | `InputTests`, `CommandDispatchTests`, Lesson 10 console checks |
| AGB-NFR-004 | Exercise the full game's terminal outcomes | [Demonstration routes](README.md#demonstration-routes) and `Program.Main` | Lesson 10 records victory, Grue defeat, Goblin defeat, and QUIT |
| AGB-NFR-005 | Build, test, and run from the solution | [Solution](AdventureGame1.slnx), [setup instructions](README.md#clone-build-test-and-run) | Lesson 10 records a successful build and 98 passing tests |
| AGB-NFR-006 | Give contextual narration when the Grue interrupts a command | `ICommand.DescribeInterruptedAttempt`, `Program.Main` | `GrueCommandTests.InterruptedCommands_KeepTheirNarrationAndSkipNormalEffects` |

## GDD references to confirm

Match the remaining functional references, including AGB-FR-017 through AGB-FR-019, with the official GDD. The implementation and tests already provide evidence for the following behaviors.

| Behavior | Implementation | Evidence |
| --- | --- | --- |
| A local Lever reveals a passage and preserves its state | `InteractCommand`, `Lever`, `Room.Connect` | `LeverTests`, `GrueCommandTests.Lever_PassageAppearsOnlyAfterInteractionAndPersists` |
| A Goblin wounds the player on a guarded move and can defeat a wounded player | `Goblin`, `Player.TryMove`, `PlayerHealth` | `GoblinTests.GuardedMovement_WoundsThenDefeatsWithoutMoving` |
| A Potion heals the wounded player and consumes the used instance | `Potion.TryUse`, `Player` | `ItemUseTests.Potion_HealsWoundedPlayerAndConsumesOnlyThatInstance` |
