# hideObjectGlobal

Hides an object globally and disables simulation after all processing has completed.

If no target object is passed in `fg2_onCompleteArgs`,
the device itself will be hidden.

---

# fg2_onCompleteArgs Format

```sqf
[]
```

OR

```sqf
[targetObject]
```

---

# Example - Hide Device Itself

```sqf
this setVariable ["fg2_onCompleteEvent", "fg2_completion_hideObjectGlobal", true];

this setVariable [
    "fg2_onCompleteArgs",
    [],
    true
];
```

---

# Example - Hide Another Object

Vehicle variable name:

```text
fg2_target_vehicle_1
```

Laptop:

```sqf
this setVariable ["fg2_onCompleteEvent", "fg2_completion_hideObjectGlobal", true];

this setVariable [
    "fg2_onCompleteArgs",
    [fg2_target_vehicle_1],
    true
];
```

---

# Notes

* Executes server-side
* Uses `hideObjectGlobal true`
* Disables simulation globally
* Intended for cleanup and hidden-object workflows
* Object technically still exists
* Can be reversed manually later
