# destroyObject

Destroys an object by setting damage to 1 after all processing has completed.

If no target object is passed in `fg2_onCompleteArgs`,
the device itself will be destroyed.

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

# Example - Destroy Device Itself

```sqf
this setVariable ["fg2_onCompleteEvent", "fg2_completion_destroyObject", true];

this setVariable [
    "fg2_onCompleteArgs",
    [],
    true
];
```

---

# Example - Destroy Another Object

Vehicle variable name:

```text
fg2_target_vehicle_1
```

Laptop:

```sqf
this setVariable ["fg2_onCompleteEvent", "fg2_completion_destroyObject", true];

this setVariable [
    "fg2_onCompleteArgs",
    [fg2_target_vehicle_1],
    true
];
```

---

# Notes

* Executes server-side
* Uses `setDamage 1`
* Preserves wrecks and destruction effects
* Intended for cinematic or gameplay destruction
* Supports vehicles, objects and structures
