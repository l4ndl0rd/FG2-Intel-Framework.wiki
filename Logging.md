# Logging

The FG2 Intel Framework uses a centralized logging system through:

```sqf
fg2_fnc_log
```

This keeps all runtime logging consistent across the framework.

---

# Basic Usage

```sqf
["INFO", "Framework initialized"] call fg2_fnc_log;
```

---

# Format

```sqf
[level, message, optionalArguments]
```

---

# Parameters

| Parameter         | Description                    |
| ----------------- | ------------------------------ |
| level             | INFO / WARN / ERROR            |
| message           | Log message                    |
| optionalArguments | Values used in `%1`, `%2`, etc |

---

# Example - Simple Log

```sqf
["INFO", "Terminal opened"] call fg2_fnc_log;
```

---

# Example - Formatted Log

```sqf
["INFO", "Registered device: %1", [_device]] call fg2_fnc_log;
```

---

# Example - Multiple Arguments

```sqf
["INFO", "Job %1 started on %2", [_jobId, _device]] call fg2_fnc_log;
```

---

# Output Example

```text
[FG2][INFO] Framework initialized
[FG2][INFO] Registered device: Laptop_01
[FG2][WARN] Device already registered
[FG2][ERROR] Invalid job ID
```

---

# Log Levels

## INFO

Normal runtime information.

Examples:

* initialization
* queue execution
* completion execution
* UI updates

---

## WARN

Recoverable problems.

Examples:

* duplicate registration
* missing optional data
* invalid targets

---

## ERROR

Critical failures.

Examples:

* invalid config
* missing jobs
* invalid completion events

---

# Log Destination

All logs are written into the Arma 3 RPT log.

Client:

```text
C:\Users\<USER>\AppData\Local\Arma 3
```

Dedicated server:

```text
serverProfile\
```

---

# Recommended Usage

Use logging for:

* initialization
* synchronization
* queue flow
* completion effects
* mission integration
* debugging

Avoid:

* excessive UI spam
* per-frame logging
* unnecessary polling logs

---

# Design Goal

The logging system is designed to:

* simplify debugging
* standardize runtime reporting
* improve multiplayer troubleshooting
* support long-term framework scalability
