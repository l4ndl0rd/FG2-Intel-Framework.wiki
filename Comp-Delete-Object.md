# deleteObject

Deletes an object globally after all processing has completed.

If no target object is passed in `fg2_onCompleteArgs`,
the device itself will be deleted.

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

# Example - Delete Device Itself

```sqf
this setVariable ["fg2_onCompleteEvent", "fg2_completion_deleteObject", true];

this setVariable [
    "fg2_onCompleteArgs",
    [],
    true
];
```

---

# Example - Delete Another Object

Vehicle variable name:

```text
fg2_target_vehicle_1
```

Laptop:

```sqf
this setVariable ["fg2_onCompleteEvent", "fg2_completion_deleteObject", true];

this setVariable [
    "fg2_onCompleteArgs",
    [fg2_target_vehicle_1],
    true
];
```

---

# Notes

* Executes server-side
* Deletes object globally
* Intended for permanent cleanup
* Object no longer exists after execution
* Works with editor-placed and runtime objects
