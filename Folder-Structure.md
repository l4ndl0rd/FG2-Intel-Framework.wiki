# Folder Structure

The FG2 Intel Framework is separated into modular systems.

```text
fg2_intelFramework/
│
├── bootstrap/
│   ├── fn_initFramework.sqf
│   └── fn_initCompletionEffects.sqf
│
├── core/
│   ├── fn_addIntelJob.sqf
│   ├── fn_autoRegisterDevices.sqf
│   ├── fn_cancelJob.sqf
│   ├── fn_executeJob.sqf
│   ├── fn_jobRouter.sqf
│   ├── fn_pauseJob.sqf
│   ├── fn_pushQueue.sqf
│   ├── fn_registerDevice.sqf
│   └── fn_resumeJob.sqf
│
├── interaction/
│   └── fn_initDeviceActions.sqf
│
├── ui/
│   ├── fn_openTerminal.sqf
│   ├── fn_updateTerminal.sqf
│   └── RscFG2Terminal.hpp
│
├── util/
│   └── fn_log.sqf
│
├── CfgFunctions.hpp
└── CfgFG2IntelFramework.hpp
```

---

# bootstrap/

Contains framework initialization logic.

## fn_initFramework.sqf

Responsible for:

* framework startup
* server initialization
* event registration
* auto-registration startup

## fn_initCompletionEffects.sqf

Registers all completion effect handlers.

---

# core/

Contains all runtime processing logic.

## fn_addIntelJob.sqf

Creates and queues jobs.

## fn_jobRouter.sqf

Controls queue execution flow.

## fn_executeJob.sqf

Handles active processing and progress updates.

## fn_pauseJob.sqf

Pauses active processing.

## fn_resumeJob.sqf

Resumes paused processing.

## fn_cancelJob.sqf

Cancels active processing and clears queues.

## fn_registerDevice.sqf

Registers runtime devices.

## fn_autoRegisterDevices.sqf

Automatically scans and registers all devices.

## fn_pushQueue.sqf

Adds jobs into the runtime queue.

---

# interaction/

Contains ACE interaction logic.

## fn_initDeviceActions.sqf

Registers ACE actions for devices.

---

# ui/

Contains all UI systems.

## fn_openTerminal.sqf

Opens the terminal UI.

## fn_updateTerminal.sqf

Handles runtime UI updates.

## RscFG2Terminal.hpp

Main terminal dialog definition.

---

# util/

Contains helper functions.

## fn_log.sqf

Centralized framework logging function.

---

# Design Philosophy

The framework separates:

* initialization
* runtime logic
* UI
* interaction
* debugging
* completion systems

This keeps the framework modular and scalable.
