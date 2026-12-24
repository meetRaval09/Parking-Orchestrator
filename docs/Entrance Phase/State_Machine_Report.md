# State Machine Report

## Overview -

### The entrance phase is governed by one state machine -- the Entrance Gate -- which owns the sequence from the vehicle arriving on the weighing pad to the barrier closing behing it. It runs on a the Raspberry Pi 3 B+, because every transition it makes depends on bay state or the vehicle database, and both live on the Pi.

## One smaller machine runs on the ESP32-S3: the Barrier Interlock. It exists because a close command must be held the instant the clearance beam breaks, and a reaction that waits for a serial round trip is a reaction that comes too late. It is named here because invariant 5 depends on it.

### Two other machines are touched but not owned here. The <b>Spot</b> machine makes its <b>FREE -> Reserved</b> transition on a command from this phase, and the <b>Vehicle</b> machine is created by this phase and handed on the parking phase. Both are defined in their own section; this document names only the transition the entrance causes.//

### Exactly one Entrance Gate machine exist.

# 1. State -

| State | Meaning -> "right now the gate is..." |
|---|---|
| <b>IDLE</b> | Lane empty and in service. Barrier closed, lane LED green, driver status LED red, LCD showing the default message. The load cell is polled. |
| <b>WEIGHING</b> | A load is on the pad and the running peak is being tracked. Lane LED red for the whole of the rest of the cycle. |
| <b>POSITIONING</b> | Weight accepted as a vehicle. The driver has beenm asked to stop at the sign and teh ultrasonic is checking alignment. |
| <b>READING_TAG</b> | A vehicle is correctly positioned, positioned LED green and the reader is being polled for a tag. |
| <b>GRANTED</b> | A bay is reserved. LCD shows the bay number. driver status LED yellow, barrier commanded open. Waiting for the vehicle to reach the barrier. |
| <b>PASSING</b> | The clearance beam is broken. The vehicle is under the barrier. |
| <b>CLOSING</b> | The beam has restored. The barrier has been commanded close. |
| <b>REFUSED</b> | The vehicle has been turned away and asked to leave. Carries a reason: <b>WEIGHT</b> or <b>UNREADABLE</b>. Waiting for the lane to clear. |
| <b>REFUSED_FULL</b> | The vehicle is identified but no spot is free. LCD shows <b>Car Park Full</b>. Waiting for a bay to free or for the vehicle to leave. |
| <b>OUT_OF_SERVICE</b> | A hard fault. Lane withdrawn from service, attendant notified. Waiting for a person. |

### <b>Initial state</b>: <b>IDLE</b>, entered at system start after initialisation.

### <b>Terminal state</b>: none. The gate cycles indefinitely.

### <b>Why REFUSED carries a reason instead of spliting into two states</b>

#### <b>RESUSED(WEIGHT)</b> and <b>REFUSED(UNREADABLE)</b> leave by exactly the same doors -- the lane clears and the gate resets, or the lane-clear timer expires and the gate goes out of service. By the rule below they are one state.

#### <b>REFUSED_FULL</b> is separate because it leaves by a door the other two do not have: it resolves on its own when any bay becomes <b>FREE</b>. Nothing a driver or a timer does will make an unreadable tag readable, and no bay freeing will bring a rejected weight back into range.

#### The rule applied here: if two situations leave by the same exits, they are one state with a reason field. If they leave by different exits, they are different states. Collapsing REFUSED_FULL into REFUSED would hide the fact that one is self-healing and one is not. Splitting WEIGHT from UNREADABLE would add a state that behaves identically to its twin.

### <b>Why <u>DERADED</u> is not a state -

#### A camera fault does not change what the gate is doing -- it changes how thoroughly it records. Modelling it as a state would need a degraded twin of every state above, doubling the machine for new new behaviour. It is a mode flag --

| Flag | Set false When | Effect |
|---|---|---|
| <b>IMAGE_AVAILABLE</b> | The camera reports a capture error or returns no frame | The capture action is skipped; the session record is flagged <b>IMAGE_UNKNOWN</b> |

#### Owned by the Pi. Restored only by successful capture after a fault.

#### 

# 2. Events -

| ID | Event | Source |
|---|---|---|
| E1 | <b>Object_detected</b> | Ultrasonic below threshold |
| E2 | <b>Object_cleared</b> | Ultrasonic above threshold |
| E3 | <b>vehicle_settled</b> | Distance stable at read position for T. |
| E4 | <b>tag_read(uid)</b> | Entrance RC522 |
| E5 | <b>read_timeout</b> | No tag within T<subset>2</subset> |
| E6 | <b>attempts_exhausted</b> | Attempt counter reached limit |
| E7 | <b>identity_complete</b> | Record created and found |
| E8 | <b>identity_failed</b> | Record lookup error |
| E9 | <b>spot_reserved(n)</b> | Spot machine confirmed <b>FREE->RESERVED</b> |
| E10 | <b>no_spot_free</b> | No spot in state <b>FREE</b> |
| E11 | <b>clearance</b> | Entrance clearance beam broken, the restored |
| E12 | <b>open_timeout</b> | No clearance within T<subset>3</subset> | 
| E13 | <b>barrier_closed</b> | Servo reached closed position |
| E14 | <b>spot_became_free</b> | Spot machine reported any spot -> <b>FREE</b> |
| E15 | <b>staff_clear</b> | Staff reset the gate |
| E16 | <b>sensor_fault(src) | HX711 or camera reported unavailable |

# 3. Transition Table -

| No. | Current | Event | Guard | Action | Next |
|---|---|---|---|---|---|
| T1 | <b>IDLE</b> | E1 | --- | Start approach timer | <b>APPROACHING</b> |
| T2 | <b>APPROACHING</b> | E3 | --- | <b>Attempts = 0</b>; screen <b>Present Tag</b> | <b>READING_TAG</b> |
| T3 | <b>APPROACHING</b> | E2 | --- | Cancel timer | <b>IDLE</b> |
| T4 | <b>READING_TAG</b> | E4 | --- | Hold UID | <b>IDENTIFYING</b> |
| T5 | <b>READING_TAG</b> | E5 | <b>Attempts < limit | <b>Attempts + 1; screen <b>Try Again</b> | <b>READING_TAG</b> |
| T6 | <b>READING_TAG</b> | E6 | --- | Notify staff; screen <b>Assistance Coming</b> | <b>REFUSED_UNREADABLE</b> |
| T7 | <b>READING_TAG</b> | E2 | --- | Abandon | <b>IDLE</b> | 
| T8 | <b>IDENTIFYING</b> | E7 | --- | Create or update record; status <b>PROCESSING</b> | <b>ASSIGNING</b> |
| T9 | <b>IDENTIFYING</b> | E8 | --- | Notify staff | <b>REFUSED_UNREADABLE</b> |
| T10 | <b>IDENTIFYING</b> | E16 | --- | Cleared the affected mode flag; flag the record; continue. | <b>IDENTIFYING</b> |
| T11 | <b>ASSIGNING</b> | E9 | --- | Write <b>assigned spot = n; screen <b>Go To Spot n</b> | <b>OPENING</b> |
| T12 | <b>ASSIGNING</b> | E10 | --- | Screen <b>Car Park Full</b> | <b>REFUSED_FULL</b> |
| T13 | <b>OPENING</b> | E11 | --- | --- | <b>WAITING_CLEARANCE</b> |
| T14 | <b>WAITING_CLEARANCE</b> | E11 | --- | Command close | <b>CLOSING</b> |
| T15 | <b>WAITING_CLEARANCE</b> | E12 | --- | Command close; release reservation; spot -> <b>FREE</b> | 
| T16 | <b>CLOSING</b> | E13 | --- | LED red; screen default; hand vehicle to parking phase | <b>IDLE</b> |
| T17 | <b>REFUSED_FULL</b> | E14 | Vehicle still at gate | Re-enter assignment | <b>ASSIGNING</b> |
| T18 | <b>REFUSED_FULL</b> | E2 | --- | Discard record | <b>IDLE</b> |
| T19 | <b>REFUSED_UNREADABLE</b> | E15 | --- | Reset | <b>IDLE</b> |

### T15 is the transition worth reading twice. A vehicle that is granted entry but never passes through must not keep a spot reserved. Without it, every abandoned approach permanently costs the car park one day.

## Unexpected events -

### Filling every state * event cell produce a 10 * 16 grid, most of it noise. The policy instead: 

#### <u>Any event not listed above is ignored and logged. It does not change state.</u>

### Two exception, which are listed because ignoring them would be wrong -

| Current | Event | Handling |
|---|---|---|
| <b>OPENING</b>,<b>WAITING_CLEARANCE</b>,<b>CLOSING</b> | E4 <b>tag_read</b> | Ignored. A second tag presented while a car is passing must not start a new entry sequence. | 
| any | E16 <b>sensor_fault</b> | Clears the mode flag immediately, in any state. Does not change state. |

### The grid was still checked cell by cell. The document records only the cells whose answer is not "ignore".

# 4. Diagram -

<p align="center">
    <img src="./Entrance_Phase_State_Machine.png" alt="System Architecture" width="800">
</p>

# 5. Invariants -

## True in every state, at all times :

### 1. The barrier opens only when a spot is <b>RESERVED</b> for the vehicle at the gate.
### 2. At most one vehicle is being processed at the gate at any movement.
### 3. <b>FREE -> RESERVED</b> is the only entry into <b>RESERVED</b>, and only this phase commands it.
### 4. No vehicle record exist without a tag UID.
### 5. The barrier never closes while the clearance beam is broken - enforced on the Arduino, not by this machine.
### 6. Every state except <b>IDLE</b> has a timeout. No state can be occupied indefinitely without an external event.
### 7. Leaving <b>ASSIGNING</b> without reaching <b>CLOSING</b> release the reservation.

# Failure and degraded behaviour -

| Failure | Detection | Response | Entry still possible? |
|---|---|---|---|
| HX711/load cell | No valid reading within timeout | <b>WEIGHT_AVAILABLE = false</b>; record flagged <b>WEIGHT_UNKNOWN</b> | Yes |
| Entrance camera | Capture error or no frame | <b>IMAGE_AVAILABLE = false</b>; record flagged <b>IMAGE_UNKNOWN</b> | Yes |
| Entrance RFID reader | Attempts exhausted on every vehicle | <b>REFUSED_UNREADABLE</b>; staff notified | No |
| Servo/barrier | No close confirmation within timeout | Gate out of service; staff notified | No |
| Power loss | --- | Backup battery holds the servo. On restore the barrier position is unknown: command close, then <b>IDLE</b> | After re-init |

# Interaction with other machines -

| This machine | Event in | Causes |
|---|---|---|
| <b>ASSIGNING -> OPENING</b> | T11 | Spot n: <b>FREE -> RESERVED</b> |
| <b>WAITING_CLEARANCE -> CLOSING</b> on timeout | T15 | Spot n: <b>RESERVED -> FREE</b> |
| <b>CLOSING -> IDLE</b> | T16 | Vehicle enters <b>PROCESSING</b>; control passes to the parking phase |
| <b>REFUSED_FULL -> ASSIGNING</b> | T17 | Triggered by the spot machine reporting any spot -> <b>FREE</b> | 