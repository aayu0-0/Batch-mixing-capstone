# PLC Batch-Mixing Process Controller

A simulated industrial batch-mixing process built in **TIA Portal (SCL)** on an S7-1212C. This project pulls together six-state process sequencing, closed-loop PID temperature control, structured data logging, and a real fault-handling/safety layer into one self-contained controller.

It was built as the capstone of a self-directed PLC/SCADA learning track, coming from an embedded systems background (STM32, FreeRTOS, C/C++).

---

## What it does

The controller runs a typical batch process: fill a tank, heat and hold it at a setpoint temperature while mixing, drain it, log the batch, and repeat — with three independent safety checks that can interrupt the process at any point and lock it into a fault state until a human clears it.

| State | Behavior |
|---|---|
| **0 — IDLE** | All actuators off. Waits for a `Start_Batch` signal. Resets peak-temperature tracking and increments the batch counter on start. |
| **1 — FILLING** | Inlet valve open, mixer on. Transitions out once tank level reaches setpoint. |
| **2 — HEATING_HOLDING** | Mixer on, PID control loop active, driving a heater output to reach and hold the target temperature for a dwell period. |
| **3 — DRAINING** | Outlet valve open, mixer off. Transitions out once tank level drops below threshold. |
| **4 — DONE** | Logs the completed batch (number, peak temperature, fault status) into a ring buffer, then returns to IDLE. |
| **9 — FAULT** | Latched. All actuators forced off. Requires an explicit `Reset_Fault` signal to clear. |

## Safety logic

Three faults are checked every scan, independently of the main state machine, and are each deliberately scoped rather than treated identically:

- **High temperature** — checked unconditionally, in any state.
- **Low level while heating** — checked only during HEATING_HOLDING.
- **Overfill** — checked only during FILLING.

This scoping was a deliberate design choice rather than an oversight: checking overfill only during FILLING (instead of unconditionally) is a simpler, narrower safety net that doesn't catch every possible failure mode (e.g. a stuck-open inlet valve during a later state) — a realistic example of the kind of scope trade-off that comes up in real safety logic design, not just an idealized "check everything always."

Any fault trip forces all actuators off and jumps the process directly into the FAULT state, overriding whatever the main sequence was doing.

## Process control

Temperature control during HEATING_HOLDING uses a real `PID_Compact` instance, not a simplified on/off bang-bang controller. Getting this working correctly meant:
- Driving the `Mode`/`ModeActivate` parameters explicitly, since `PID_Compact` doesn't run in automatic mode by default just because its other pins are wired.
- Discovering that `Mode` is an `InOut` parameter and can't be assigned a literal through standard named-parameter call syntax — it needs to be written as a direct member assignment (`#MyPID.Mode := 3;`) before the call, not passed inside it.

## Data logging

Each completed batch is logged — not sampled periodically — into a 10-slot ring buffer using a custom `BatchLog` UDT (`BatchNumber`, `PeakTemp`, `FaultOccurred`), with the index wrapping via modulo so the oldest record is overwritten once the buffer fills.

## Project structure

```
/src
  BatchMixingFB.scl       — main function block (full state machine + fault logic)
/docs
  state-diagram.png        — visual overview of the 6-state process and fault paths
  capstone-notes.md         — design decisions and scope trade-offs made along the way
```

## Built with

- Siemens TIA Portal (SCL / Structured Control Language)
- S7-1212C (simulated via PLCSIM)
- `PID_Compact` technology object
- Custom UDT for structured batch records

## Background

This is one of three self-study PLC projects — alongside a [traffic light controller](#) (ladder logic + an SCL rebuild used to demonstrate scan-cycle read/write ordering) and a [conveyor sorting state machine](#) — built while teaching myself industrial control fundamentals from the ground up, with a particular focus on where PLC/scan-cycle thinking diverges from RTOS/embedded thinking rather than just where the two overlap.

## Status

Logic is complete and compiles clean with zero errors. Live force-testing in PLCSIM is the one remaining step before calling this fully verified end-to-end.
