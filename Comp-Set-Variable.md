# setVariable

Sets a variable on an object after all processing has completed.

If no target object is passed,
the variable will be set on the device itself.

---

# fg2_onCompleteArgs Format

```sqf
["variableName", value, public]
```

OR

```sqf
[targetObject, "variableName", value, public]
```

---

# Example - Set Variable On Device

```sqf
this setVariable ["fg2_onCompleteEvent", "fg2_completion_setVariable", true];

this setVariable [
    "fg2_onCompleteArgs",
    ["fg2_terminalCompleted", true, true],
    true
];
```

---

# Example - Set Variable On Another Object

Vehicle variable name:

```text
fg2_target_vehicle_1
```

Laptop:

```sqf
this setVariable ["fg2_onCompleteEvent", "fg2_completion_setVariable", true];

this setVariable [
    "fg2_onCompleteArgs",
    [fg2_target_vehicle_1, "fg2_unlocked", true, true],
    true
];
```

---

# Parameter Explanation

| Parameter    | Description                |
| ------------ | -------------------------- |
| variableName | Variable name to set       |
| value        | Value assigned to variable |
| public       | Broadcast globally         |

---

# Notes

* Executes server-side
* Supports device and external targets
* Uses synchronized `setVariable`
* Intended for mission-state progression
* Useful for triggers, conditions and mission logic
