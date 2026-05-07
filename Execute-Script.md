# executeScript

Executes a custom SQF script server-side after all processing has completed.

This is intended for highly custom mission logic that should not be hardcoded into the framework itself.

The script receives:

```sqf
[_device, _jobId, _customArgs]
```

---

# fg2_onCompleteArgs Format

```sqf
["pathToScript"]
```

OR

```sqf
["pathToScript", customArgs]
```

---

# Example - Execute Simple Script

```sqf
this setVariable ["fg2_onCompleteEvent", "fg2_completion_executeScript", true];

this setVariable [
    "fg2_onCompleteArgs",
    [
        "scripts\mission\myScript.sqf"
    ],
    true
];
```

---

# Example - Execute Script With Arguments

```sqf
this setVariable ["fg2_onCompleteEvent", "fg2_completion_executeScript", true];

this setVariable [
    "fg2_onCompleteArgs",
    [
        "scripts\mission\unlockLab.sqf",
        [fg2_target_vehicle_1]
    ],
    true
];
```

---

# Example Script

File:

```text
scripts\mission\unlockLab.sqf
```

Content:

```sqf
params ["_device", "_jobId", "_customArgs"];

private _vehicle = _customArgs param [0, objNull];

if (isNull _vehicle) exitWith {};

_vehicle lock 0;

diag_log format [
    "[FG2] unlockLab.sqf executed. Device: %1 | Job: %2 | Vehicle: %3",
    _device,
    _jobId,
    _vehicle
];
```

---

# Notes

* Scripts execute server-side
* Script paths are relative to the mission root
* Scripts should contain their own validation logic
* Intended for advanced/custom mission behavior
* Recommended over raw code execution for maintainability and debugging
