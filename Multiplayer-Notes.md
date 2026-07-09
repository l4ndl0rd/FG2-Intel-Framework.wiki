# Multiplayer Notes

## Server authority

Job execution runs on the server only.

Device discovery is server-authoritative as well. Clients add local ACE interactions only for devices published through the framework registry.

## Public variables

Use:

```sqf
_object setVariable ["name", value, true];
```

The final `true` broadcasts the variable.

## Doors

Door lock state uses object variables. Door opening uses remote execution for better multiplayer consistency.

## JIP

Completion states should be set globally so join-in-progress clients inherit the result.

Registered devices should be available through the framework registry so JIP clients can add the correct local ACE interactions without scanning all mission objects.