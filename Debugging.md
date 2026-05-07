# Debugging

The framework includes centralized debugging and runtime logging support.

Most runtime systems report:

* initialization state
* queue state
* execution state
* completion execution
* validation failures
* synchronization issues

---

# Logging Function

Primary logging function:

```sqf
["INFO", "Message"] call fg2_fnc_log;
```

---

# Log Levels

| Level | Purpose                    |
| ----- | -------------------------- |
| INFO  | Normal runtime information |
| WARN  | Recoverable problems       |
| ERROR | Serious failures           |

---

# Example - INFO

```sqf
["INFO", "Framework initialized"] call fg2_fnc_log;
```

---

# Example - WARN

```sqf
["WARN", "Device already registered: %1", [_device]] call fg2_fnc_log;
```

---

# Example - ERROR

```sqf
["ERROR", "Invalid job ID: %1", [_jobId]] call fg2_fnc_log;
```

---

# RPT Logging

Framework logs appear in the Arma 3 RPT log.

Typical locations:

```text
C:\Users\<USER>\AppData\Local\Arma 3
```

Dedicated server:

```text
serverProfile\
```

---

# Recommended Debugging Workflow

## 1. Verify Initialization

Check RPT for:

```text
Completion effects initialized
Framework initialized
```

---

## 2. Verify Device Registration

Check:

```text
Registered device
```

messages.

---

## 3. Verify Job Start

Check:

```text
Job request received
```

messages.

---

## 4. Verify Completion Execution

Check:

```text
Completion effect executed
```

messages.

---

# Common Issues

| Problem               | Typical Cause             |
| --------------------- | ------------------------- |
| Device not registered | Missing `fg2_deviceClass` |
| Job does not start    | Invalid job ID            |
| Completion not firing | Queue not fully completed |
| Marker not revealing  | Invalid marker name       |
| Door not unlocking    | Wrong door index          |

---

# Design Philosophy

The framework intentionally logs aggressively during development.

This improves:

* multiplayer debugging
* synchronization troubleshooting
* mission integration
* future scalability
