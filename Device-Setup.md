# Device Setup

A device is any editor object with `fg2_deviceClass` set.

## Basic device

```sqf
this setVariable ["fg2_deviceClass", "HACK_TERMINAL", true];
```

The class must exist in `CfgFG2IntelFramework >> Devices`.

## Registration note

Devices are registered by the framework based on `fg2_deviceClass`.

Client-side ACE interactions are only added for devices that are present in the framework device registry (`fg2_allDevices`). This avoids expensive broad object scans on large multiplayer missions.

For mission makers this means: do not add ACE actions manually and do not rely on unregistered objects. A device must have a valid `fg2_deviceClass`, and that class must exist in `CfgFG2IntelFramework >> Devices`.

## Device with completion effect

```sqf
this setVariable ["fg2_deviceClass", "HACK_TERMINAL", true];
this setVariable ["fg2_onCompleteEvent", "fg2_completion_hideObjectGlobal", true];
this setVariable ["fg2_onCompleteArgs", [fg2_target_vehicle_1], true];
```