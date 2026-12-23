# Component Ownership Report

### This document records, for every physical component in the entrance phase, which device it is wired to, which device decides what it does, and which language the controlling code is written in. 

## Conventions

Throughout this document, **Pi** means the **Raspberry Pi 3 B+**, and **Controller** means the **ESP32-S3**.

**Hardware Owner** - the device whose physical pins the component is wired to. Exactly one per component.

**Decision Owner** - the device that decides what the component should do. Exactly one per component.

**Controlling Programming Language** - the language of the code that drives the wire. Not every language in the control path.

Parts have no owner are listed separately, because no software reads or writes them.

## Component Ownership Table

| Component | Hardware Owner | Decision Owner | Controlling Programming Language |
|---|---|---|---|
| Load Cell | HX711 | Pi | --- |
| HX711 amplifier | Controller | Pi | C++ |
| Ultrasonic Distance Sensor (HC-SR04P) | Controller | Pi | C++ |
| RFID Reader (RC522) - entrance unit, 1 of 6 in the full system | Controller | Pi | C++ |
| Clerance Sensor (IR break-beam) | Controller | Controller | C++ |
| Servo Motor (Barrier) | Controller | Pi - open intent<br>Controller - abort close  | C++ |
| Entrance LCD Screen (16*2,I<sup>2</sup>C) | Controller | Pi | C++ |
| Entrance Lane LED Light (Red/Green) | Controller | Pi | C++ |
| Driver Status LED (Red/Yellow/Green) | Controller | Pi | C++ |
| Entrance Camera | Pi | Pi | Python |
| Breadboard | --- | --- | --- | 
Backup Battery | --- | --- | --- |

## Parts With No Owner

No pin, no owner, no code.

| Part | Purpose |
|---|---|
| Base Deck, 12 mm Plywood | Carries every component. Non-metallic so RFID field passes through it |
| Weighing plate | Sits on the load cell. Longer than the vehicle wheelbase so the full weight rests on it at the peak of the pass. Clear of the deck on all sides, or load bypasses the cell |
| STOP HERE sign | Tells the driver where to stop. Needs no sensing and cannot fail |
| Breadboard | Carries connections between the controller and the components |
| BSS138 level converter | Inline between the 5 V LCD bus and the 3.3 V controller. Active silicon, but nothing addresses it. |
| Backup Battery | Powers the barrier servo through the power cut. Listed because the servo's stall current is the largest drawn in the system, and an undocumented power source is an undocumented failure mode |
| Jumper wires, resistors, header pins | Wiring |

## Data Ownership Table

| Data | Owner | Created | Updated | Notes |
|---|---|---|---|---|
| Vehicle record (tag UID -> vehicle) | Pi | first read of an unknown tag | Never - the UDI per vehicle is permanent | the controller transports the UID, never interprets it |
| Session Record | Pi | Entrance -- at the tag read, the movement identity exists | Entrance (bay assigned, status), parking, exit | Holds UID, entry timestamp, peak weight, assigned bay, status |
| Peak Weight | Pi | Entrance -- written into the session record at its creation | Never | Measured by the controller, stored by the Pi. Without this row the measurement has no home |
| assigned_spot | Pi | Entrance -- when the bay is reserved | Parking phase -- re-route only | Field of the session record. One writer, or two vehicles are given the same bay |
| Bay state (FREE/RESERVED/HELD/OCCUPIED) | Pi | System starts - all bays FREE | Entrance (FREE->RESERVED, then RESERVED->HELD or RESERVED->FREE), parking, exit | FREE means unassigned and physical empty |
| Lane event log | Pi | One row per terminal outcome | Append only, never updated | Covers outcomes that never reach a session record |


## Lane event outcomes

Every terminal in the entrance flowchart maps to exactly one of these. The log carries timestamp, peak weight, outcome, and UID where one was read.

| Outcome | Reached When |
| <b>ADMITTED</b> | Bay assigned, vehicle passed the barrier |
| <b>REJECTED_WEIGHT</b> | Peak outside the vehicle range |
| <b>REJECTED_TAG</b> | No tag read within the wait |
| <b>REJECTED_FULL</b> | No bay free |
| <b>ABANDONED</b> | Driver left the stop window, before or after assignment |
| <b>FAULT_PAD</b> | Load never cleared the pad after 3 attempts |
| <b>FAULT_ALIGNMENT</b> | Position check failed after 5 attempts |
| <b>FAULT_CLERANCE</b> | Vehicle never completed its passage under the barrier |
| <b>FAULT_WATCHDOG</b> | Object in the lane with no weight event |

## Component Purpose

| Component | Purpose |
|---|---|
| Load Cell | Detects vehicle arrival and measures gross weight as the vehicle rolls across the plate. A strain-gauge transducer with no digital interface -- its four wires terminate at the HX711, never at a microllercontroller pin |
| HX711 amplifier | Amplifies and digities the load cell signal. RATE pin tied high for 80 samples per second; the default 10 SPS is too slow to catch the peak of a rolling pass |
| Ultrasonic Distance Sensor (HC-SR04P) | Confirms the vehicle has stopped within the stop window before the tag is read. Also answers whether the stop window has cleared on every exit path. Serves the watchdog; an object in the lane for more than 10 s with no weight event is either a failed load cell or a vehicle that entered during another session, and both need a human |
| RFID Reader | Reads the tag of each vehicle entering the car park. Supplies identity; the reader that sees the tag also supplies location |
| Clearance Sensor | Confirms the vehicle has fully passed the barrier. Broken then restored is unambiguous in a way that a distance reading is not -- it distinguishes a vehicle driving through from one reversing out |
| Servo Motor (Barrier) | Lift the barrier to 90* to admit a vehicle and returns it to 0* once a vehicle has passed or the session has ended |
| Entrance LCD Screen | Shows the current message to the driver. The only wrriten channel between system and driver |
| Entrance LED light (Red/Green) | Shows whether the lane will accept the vehicle. Green when idle, red for the whole duration of the session. This is what enforces one vehicle at a time in the lane |
| Driver Status LED | Signals the driver's own state at the stop window and barrier. Green when the vehicle is correctly positioned, yellow to proceed through the open barrier, red otherwise |
| Entrance Camera | Captures and stores an image of the vehicle againts its session record. It makes no decision and the barrier never waits on it |


## LED Precedence

The two LED's are separate comnponents with separate jobs, and they are never in conflict:

    -> The lane signal LED is red for the entire duration of a session and green only wjen the lane is idle. It is set when a load is first detected on the pad and cleared on every path back to start.

    -> The driver status LED changes within a session, and is meaningless outside one.

If the two are ever built as one physical unit, the lane signal takes precedence while a session is active. 

# Why These Owners 

## Principles

### 1. One owner per wire. Every component is wired to exactly one device. Where that device is not the controller, the row says so and the reason is given below.
### 2. Decision live where the data lives. Any component whose behaviour depends on <b>assigned_spot</b> or bay state is decided by the Pi, because only the Pi holds those.
### 3. Reflexes live where the latency is. A reaction that must happen in milliseconds stays on the controller, even when the Pi owns the intent behind it.
### 4. Perception on the Pi, GPIO on the controller. Anything producing a frame is the Pi's; anything producing or reading a logic level is the controller's.

## Per component 

| Component | Why this owner |
|---|---|
| Load Cell | Owned by the HX711, not the Controller. It outputs a few millivolts and has no digital interface, so it cannot be wired to a microcontroller pin at all |
| HX711 | The controller owns DT/SCK because the read is a timing-sensitive bit shift. A Linux scheduler pause mid-read on the Pi would corrupt the sample |
| Ultrasonic Distance Sensor | The controller reports a raw distance. If it also judged "in the window", the threshold would exist in two places and could disagree |
| RFID Reader | The controller forwards the UID unaltered. Interpreting it needs the vehicle record, which is on the Pi -- deciding at the gate would require a second copy of the database, and two copies disagree |
| Clearance Sensor | The only sensor the controller both owns and interprets. Its reading drives the barrier close, and a close that waits for a round traip is a close that happens too late |
| Servo Motor | Split deliberately. The Pi owns who may enter, because that answer lives in the database. The controller owns the close, because a barrier that waits for a round trip is a barrier that closes on a car |
| Entrance LCD Screen | Single writer. Two senders interleaving on one display produce a half-overwritten message, and a driver acting on half a message does the wrong thing |
| Entrance LED Light | Single writer. The LED asserts teh entry decision; a second writer could show green while the barrier stays shut |
| Entrance Camera | The only component the Pi owns at the wire. An 8-bit microcontroller has neither the bus bandwidth nor the RAM to hold a frame, and the vision code is Python |
| Backup Battery | Not under software control. Listed because the servo's stall current is the largest draw in the system, and an undocumented power source is an undocumented failure mode |