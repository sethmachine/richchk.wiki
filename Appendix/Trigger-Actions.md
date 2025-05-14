# Trigger Actions List

This page documents all possible action types that can be used in StarCraft triggers. These action IDs are used in the [TRIG](../Sections/TRIG.md) section of Scenario.chk files.

## Overview

Trigger actions define what happens when a trigger activates. Actions are the core of StarCraft's trigger system, allowing map designers to create custom game events, missions, and interactive elements. Each action has a unique ID and specific parameters that control its behavior.

## Values

| ID | Action | Parameters |
|----|--------|------------|
| 0 | No Action | *None* |
| 1 | Victory | *None* |
| 2 | Defeat | *None* |
| 3 | Preserve Trigger | *None* |
| 4 | Wait | Time |
| 5 | Pause Game | *Single player only* |
| 6 | Unpause Game | *Single player only* |
| 7 | Transmission | Text, Unit, Location, Time, Modifier, Wave, WaveTime |
| 8 | Play WAV | Wave, WaveTime |
| 9 | Display Text Message | Text |
| 10 | Center View | Location |
| 11 | Create Unit with Properties | Player, Unit, Number, Location, UnitProperties |
| 12 | Set Mission Objectives | Text |
| 13 | Set Switch | Switch, SwitchAction |
| 14 | Set Countdown Timer | Time, Modifier |
| 15 | Run AI Script | AIScript |
| 16 | Run AI Script At Location | AIScript, Location |
| 17 | Leader Board (Control) | Text, TriggerUnit |
| 18 | Leader Board (Control At Location) | Text, TriggerUnit, Location |
| 19 | Leader Board (Resources) | Text, ResourceType |
| 20 | Leader Board (Kills) | Text, TriggerUnit |
| 21 | Leader Board (Points) | Text, ScoreType |
| 22 | Kill Unit | Player, TriggerUnit |
| 23 | Kill Unit At Location | Player, TriggerUnit, Number, Location |
| 24 | Remove Unit | Player, TriggerUnit |
| 25 | Remove Unit At Location | Player, TriggerUnit, Number, Location |
| 26 | Set Resources | Player, Number, Modifier, ResourceType |
| 27 | Set Score | Player, Number, Modifier, ScoreType |
| 28 | Minimap Ping | Location |
| 29 | Talking Portrait | Unit, Time |
| 30 | Mute Unit Speech | *None* |
| 31 | Unmute Unit Speech | *None* |
| 32 | Leaderboard Computer Players | State |
| 33 | Leaderboard Goal (Control) | Text, TriggerUnit, Number |
| 34 | Leaderboard Goal (Control At Location) | Text, TriggerUnit, Number, Location |
| 35 | Leaderboard Goal (Resources) | Text, TriggerUnit, Number, ResourceType |
| 36 | Leaderboard Goal (Kills) | Text, TriggerUnit, Number |
| 37 | Leaderboard Goal (Points) | Text, Number, ScoreType |
| 38 | Move Location | Player, TriggerUnit, SourceLocation, DestLocation |
| 39 | Move Unit | Player, TriggerUnit, Number, SourceLocation, DestLocation |
| 40 | Order | Player, TriggerUnit, SourceLocation, DestLocation, OrderType |
| 41 | Comment | Text |
| 42 | Give Units to Player | SourcePlayer, TriggerUnit, Number, Location, DestPlayer |
| 43 | Modify Unit Hit Points | Player, TriggerUnit, Number, Location, Percent |
| 44 | Modify Unit Energy | Player, TriggerUnit, Number, Location, Percent |
| 45 | Modify Unit Shield Points | Player, TriggerUnit, Number, Location, Percent |
| 46 | Modify Unit Resource Amount | Location, Number |
| 47 | Modify Unit Hanger Count | Player, TriggerUnit, Number, Location, Count |
| 48 | Pause Timer | *None* |
| 49 | Unpause Timer | *None* |
| 50 | Draw | *None* |
| 51 | Set Alliance Status | Player, Status, SecondPlayer |
| 52 | Disable Debug Mode | *None* |
| 53 | Enable Debug Mode | *None* |

## Parameter Types

The parameters used by actions include:

- **Player**: A player or group ID (see [Players and Group IDs](Players-Group-IDs.md))
- **Text**: A string reference from the [STR](../Sections/STR.md) section
- **Unit/TriggerUnit**: A unit type ID (see [Trigger Unit Types](Trigger-Unit-Types.md))
- **Location**: A location defined in the [MRGN](../Sections/MRGN.md) section
- **Switch**: A switch number (0-255) defined in [SWNM](../Sections/SWNM.md)
- **Time**: Time in game seconds or milliseconds
- **Number**: A quantity (integer)
- **Wave**: A WAV file reference from the [WAV](../Sections/WAV.md) section
- **ResourceType**: A resource type (see [Resource Types](Resource-Types.md))
- **ScoreType**: A score type (see [Score Types](Score-Types.md))
- **Modifier**: A number modifier (see [Number Modifiers](Number-Modifiers.md))
- **SwitchAction**: An action to perform on a switch (Set, Clear, Toggle, Randomize)
- **AIScript**: A 4-character AI script name
- **UnitProperties**: Properties for created units (CUWP) from [UPRP](../Sections/UPRP.md)
- **State**: True or False (enabled/disabled)
- **Status**: Alliance status (see [Alliance Statuses](Alliance-Statuses.md))
- **OrderType**: A unit order type (see [Unit Orders](Unit-Orders.md))

## Usage

In the [TRIG](../Sections/TRIG.md) section, each trigger can have up to 64 actions. When the trigger activates (all conditions are true), the actions are executed in order from first to last. The action type is stored as a u8 value, and the parameters are stored in various fields depending on the action type.

## Notes

- Actions with ID 0 (No Action) are essentially placeholder slots in the trigger structure.
- Some actions like Pause Game and Unpause Game only work in single-player games.
- The Preserve Trigger action (ID 3) can be replaced by setting the Preserve Trigger flag in the trigger's execution flags.
- Special actions like Victory, Defeat, and Draw end the game for the specified player(s).
- Leaderboard actions affect the in-game scoreboard display.
- Some actions use the same parameters for different purposes, depending on the action type.

## Related References

- [Trigger Conditions](Trigger-Conditions.md)
- [Number Modifiers](Number-Modifiers.md)
- [Players and Group IDs](Players-Group-IDs.md)
- [Trigger Unit Types](Trigger-Unit-Types.md)
- [Resource Types](Resource-Types.md)
- [Score Types](Score-Types.md)
- [Alliance Statuses](Alliance-Statuses.md)
- [Unit Orders](Unit-Orders.md)