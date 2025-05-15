# Resource Types

This page documents the resource type values used in trigger conditions and actions.

## Overview

Resource types define which kind of resource (minerals, gas, or both) a trigger condition or action refers to. These values are primarily used in resource-related trigger conditions and actions.

## Values

| ID | Name | Description |
|----|------|-------------|
| 0 | Ore/Minerals | Refers to mineral resources (blue crystals) |
| 1 | Gas | Refers to vespene gas resources |
| 2 | Ore and Gas | Refers to both mineral and gas resources combined |

## Usage

These values are used in several trigger conditions and actions:

- **Accumulate** condition: Checks if a player has gathered a certain amount of resources
- **Most Resources** condition: Checks which player has the most of a specific resource
- **Least Resources** condition: Checks which player has the least of a specific resource
- **Set Resources** action: Adds, removes, or sets a specific resource amount for a player

The resource type is stored as a byte value in the trigger data structure within the [TRIG](../Sections/TRIG.md) section.

## Notes

- In the StarCraft user interface, "Ore" is displayed as "Minerals"
- Resource gathering, spending, and management is a core gameplay mechanic
- Resource types are used in both conditions that check resource amounts and actions that modify them
- The combined "Ore and Gas" type (2) allows for conditions that check total resource wealth

## Related References

- [Trigger Conditions](Trigger-Conditions.md)
- [Trigger Actions](Trigger-Actions.md)
- [Number Modifiers](Number-Modifiers.md) - Used with Set Resources action