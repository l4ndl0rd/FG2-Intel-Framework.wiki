# Troubleshooting

## Device does not register

Check that the object has:

```sqf
this setVariable ["fg2_deviceClass", "HACK_TERMINAL", true];
```

And that the class exists in `CfgFG2IntelFramework >> Devices`.

Also check that the device is part of the framework device registry.

Since version 1.2.1, client-side ACE actions are initialized from `fg2_allDevices` instead of scanning all mission objects. This improves performance on large missions, but an object that is not registered by the framework will not receive the ACE interaction.

Debug checks:

```sqf
missionNamespace getVariable ["fg2_allDevices", []]
```

On the device object:

```sqf
_this getVariable ["fg2_deviceClass", ""]
_this getVariable ["fg2_actionsAdded", false]
```

## Completion effect does not run

Check:

- `fg2_onCompleteEvent` is on the device, not the target
- event name spelling
- `fn_initCompletionEffects.sqf` is registered in `CfgFunctions.hpp`
- `fn_initFramework.sqf` calls `fg2_fnc_initCompletionEffects`

## Marker does not reveal

Check marker name and alpha.

## Door does not unlock

Check door index and whether the building has animated doors.