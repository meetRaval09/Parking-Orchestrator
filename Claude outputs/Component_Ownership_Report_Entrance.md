# Component Ownership Report — Entrance Phase

This document records, for every physical component in the entrance phase, which device it is wired to, which device decides what it does, and which language the controlling code is written in.

## Conventions

Throughout this document, **Pi** means the **Raspberry Pi 3 Model B+**, and **Controller** means the **ESP32-S3**.

**Hardware Owner** — the device whose physical pins the component is wired to. Exactly one per component.

**Decision Owner** — the device that decides what the component should do. Exactly one per component.

**Controlling Programming Language** — the language of the code that drives the wire. Not every language in the control path.

Parts with no owner are listed separately, because no software reads or writes them.

## Component Ownership Table

| Component | Hardware Owner | Decision Owner | Controlling Programming Language |
|---|---|---|---|
| Load cell | HX711 | Pi | — |
| HX711 amplifier | Controller | Pi | C++ |
| Ultrasonic distance sensor (HC-SR04P) | Controller | Pi | C++ |
| RFID reader (RC522) — the entrance unit, one of six in the full system | Controller | Pi | C++ |
| Clearance sensor (IR break-beam) | Controller | Controller | C++ |
| Barrier servo (MG90S) | Controller | Pi — open intent<br>Controller — close | C++ |
| Entrance LCD (16×2, I²C) | Controller | Pi | C++ |
| Lane signal LED (red / green) | Controller | Pi | C++ |
| Driver status LED (red / yellow / green) | Controller | Pi | C++ |
| Entrance camera | Pi | Pi | Python |

## Parts With No Owner

No pin they are driven on, no code that reads or writes them.

| Part | Purpose |
|---|---|
| Base deck, 12 mm plywood | Carries every component. Non-metallic so the RFID field passes through it |
| Weighing plate | Sits on the load cell. Longer than the vehicle wheelbase so the full weight rests on it at the peak of the pass. Clear of the deck on all sides, or load bypasses the cell |
| STOP HERE sign | Tells the driver where to stop. Needs no sensing and cannot fail |
| Breadboard | Carries connections between the controller and the components |
| BSS138 level converter | Inline between the 5 V LCD bus and the 3.3 V controller. Active silicon, but nothing addresses it |
| Backup battery | Powers the barrier servo through a power cut. Listed because the servo's stall current is the largest draw in the system, and an undocumented power source is an undocumented failure mode |
| Jumper wires, resistors, header pins | Wiring |

## Data Ownership Table

| Data | Owner | Created | Updated | Notes |
|---|---|---|---|---|
| Vehicle record (tag UID → vehicle) | Pi | First read of an unknown tag | Never — the UID per vehicle is permanent | The controller transports the UID, never interprets it |
| Session record | Pi | Entrance — at the tag read, the first moment identity exists | Entrance (bay assigned, status), parking, exit | Holds UID, entry timestamp, peak weight, assigned bay, status |
| Peak weight | Pi | Entrance — written into the session record at its creation | Never | Measured by the controller, stored by the Pi. Without this row the measurement has no home |
| assigned_bay | Pi | Entrance — when the bay is reserved | Parking phase — re-route only | Field of the session record. One writer, or two vehicles are given the same bay |
| Bay state (FREE / RESERVED / HELD / OCCUPIED) | Pi | System start — all bays FREE | Entrance (FREE→RESERVED, then RESERVED→HELD or RESERVED→FREE), parking, exit | FREE means unassigned **and** physically empty |
| Lane event log | Pi | One row per terminal outcome | Append only, never updated | Covers outcomes that never reach a session record |

### Lane event outcomes

Every terminal in the entrance flowchart maps to exactly one of these. The log carries timestamp, peak weight, outcome, and UID where one was read.

| Outcome | Reached when |
|---|---|
| `ADMITTED` | Bay assigned, vehicle passed the barrier |
| `REJECTED_WEIGHT` | Peak outside the vehicle range |
| `REJECTED_TAG` | No tag read within the wait |
| `REJECTED_FULL` | No bay free |
| `ABANDONED` | Driver left the stop window, before or after assignment |
| `FAULT_PAD` | Load never cleared the pad after 3 attempts |
| `FAULT_ALIGNMENT` | Position check failed after 5 attempts |
| `FAULT_CLEARANCE` | Vehicle never completed its passage under the barrier |
| `FAULT_WATCHDOG` | Object in the lane with no weight event |

## Component Purpose

| Component | Purpose |
|---|---|
| Load cell | Detects vehicle arrival and measures gross weight as the vehicle rolls across the plate. A strain-gauge transducer with no digital interface — its four wires terminate at the HX711, never at a microcontroller pin |
| HX711 amplifier | Amplifies and digitises the load cell signal. RATE pin tied high for 80 samples per second; the default 10 SPS is too slow to catch the peak of a rolling pass |
| Ultrasonic distance sensor | Confirms the vehicle has stopped within the stop window before the tag is read. Also answers whether the stop window has cleared on every exit path. Serves the watchdog: an object in the lane for more than 10 s with no weight event is either a failed load cell or a vehicle that entered during another session, and both need a human |
| RFID reader | Reads the tag of each vehicle entering the car park. Supplies identity; the reader that sees the tag also supplies location |
| Clearance sensor | Confirms the vehicle has fully passed the barrier. Broken then restored is unambiguous in a way that a distance reading is not — it distinguishes a vehicle driving through from one reversing out |
| Barrier servo | Lifts the barrier to 90° to admit a vehicle and returns it to 0° once the vehicle has passed or the session has ended |
| Entrance LCD | Shows the current message to the driver. The only written channel between system and driver |
| Lane signal LED | Shows whether the lane will accept a vehicle. Green when idle, red for the whole duration of a session. This is what enforces one vehicle at a time in the lane |
| Driver status LED | Signals the driver's own state at the stop window and barrier. Green when the vehicle is correctly positioned, yellow to proceed through the open barrier, red otherwise |
| Entrance camera | Captures and stores an image of the vehicle against its session record. It makes no decision and the barrier never waits on it |

### LED precedence

The two LEDs are separate components with separate jobs, and they are never in conflict:

- The **lane signal LED** is red for the entire duration of a session and green only when the lane is idle. It is set when a load is first detected on the pad and cleared on every path back to Start.
- The **driver status LED** changes within a session, and is meaningless outside one.

If the two are ever built as one physical unit, the lane signal takes precedence while a session is active.

# Why These Owners

## Principles

**1. One owner per wire.** Every component is wired to exactly one device. Where that device is not the controller, the row says so and the reason is given below.

**2. Decisions live where the data lives.** Any component whose behaviour depends on `assigned_bay` or bay state is decided by the Pi, because only the Pi holds those.

**3. Reflexes live where the latency is.** A reaction that must happen in milliseconds stays on the controller, even when the Pi owns the intent behind it.

**4. Perception on the Pi, GPIO on the controller.** Anything producing a frame is the Pi's; anything producing or reading a logic level is the controller's.

## Per Component

| Component | Why this owner |
|---|---|
| Load cell | Owned by the HX711, not the controller. It outputs a few millivolts and has no digital interface, so it cannot be wired to a microcontroller pin at all |
| HX711 | The controller owns DT and SCK because the read is a timing-sensitive bit shift. A Linux scheduler pause mid-read on the Pi would corrupt the sample |
| Ultrasonic sensor | The controller reports a raw distance. If it also judged "in the window", the threshold would exist in two places and could disagree |
| RFID reader | The controller forwards the UID unaltered. Interpreting it needs the vehicle record, which is on the Pi — deciding at the gate would require a second copy of the database, and two copies disagree |
| Clearance sensor | The only sensor the controller both owns and interprets. Its reading drives the barrier close, and a close that waits for a round trip is a close that happens too late |
| Barrier servo | Split deliberately. The Pi owns who may enter, because that answer lives in the database. The controller owns the close, because a barrier that waits for a round trip is a barrier that closes on a car |
| Entrance LCD | Single writer. Two senders interleaving on one display produce a half-overwritten message, and a driver acting on half a message does the wrong thing |
| Lane signal LED | Single writer, and the writer must be the one that knows a session is in progress. That is the Pi |
| Driver status LED | Single writer. The LED asserts the entry decision; a second writer could show green while the barrier stays shut |
| Entrance camera | The only component the Pi owns at the wire. An 8-bit microcontroller has neither the bus bandwidth nor the RAM to hold a frame, and the vision code is Python |
| Backup battery | Not under software control. Listed because the servo's stall current is the largest draw in the system, and an undocumented power source is an undocumented failure mode |
