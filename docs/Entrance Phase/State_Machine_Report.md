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

#### There is deliberately no <b>WEIGHT_AVAILABLE</b> flag. Weight is not an enrichment, it is the gate that separates a vehicle from an object, and it runs before identity exists. A gate with no weight reading cannot tell a car from a trolley, so a load cell or HX711 fault is a hard fault that takes a lane out of service -- not a degraded mode that lets vehicles through unweighed. This is the one place where the flag model does not apply, and it is worth stating because it is the obvious thing to get wrong. 

# 2. Events -

### Every event below originates outside the machine. Counter limits and range checks are <b>guards</b>, not events, and are listed separately.

| ID | Event | Source |
|---|---|---|
| E1 | <b>load_detected</b> | HX711 sample above the arrival threshold |
| E2 | <b>load_cleared</b> | HX711 samples back below the threshold -- the vehicle is fully off the pad |
| E3 | <b>pad_timer_expired</b> | Load still on the pad after T<sub>pad</sub> |
| E4 | <b>vehicle_in_window</b> | Ultrasonic distance inside the stop window |
| E5 | <b>vehicle_outside_window</b> | Ultrasonic distance outside the stop window |
| E6 | <b>tag_read(uid)</b> | Entrance RC522 returned the UID |
| E7 | <b>tag_timer_expired</b> | No tag read within T<sub>tag</sub> |
| E8 | <b>stop_window_cleared</b> | Ultrasonic reports the stop window empty |
| E9 | <b>lane_cleared</b> | Pad and stop window both clear |
| E10 | <b>lane_clear_timer_expired</b> | Lane not clear within T<sub>lane</sub> of a refusal |
| E11 | <b>beam_broken</b> | Clearance beam interrupted |
| E12 | <b>beam_restored</b> | Clearance beam restored after being broken | 
| E13 | <b>barrier_timer_expired</b> | No <b>beam_broken</b> within T<sub>barrier</b> of commanding open |
| E14 | <b>passage_timer_expired</b> | Beam broken but not restored within T<sub>pass</sub> |
| E15 | <b>close_settled</b> | Close commanded and T<sub>settle</sub> elapsed. Assumed, not confirmed. |
| E16 | <b>bay_became_free</b> | Bay machine reported any bay -> <b>FREE</b> |
| E17 | <b>staff_clear</b> | Attendant cleared the fault and confirmed the lane empty |
| E18 | <b>watchdog_expired</b> | Object in the lane for more than T<sub>watch</sub> with no load event |

# Guards -

| Guard | Reads |
|---|---|
| <b>peak ∈ [W_min, W_max]</b> | The running peak held in WEIGHING |
| <b>pad_attempts < 3</b> | Pad entry counter |
| <b>position_attempts < 5</b> | Alignment retry counter |
| <b>claim succeeds</b> | Atomic check-and-claim across by that bay table. Succeeds only if some bay is FREE, and reserves it in the same operation |
| <b>vehile still at the stop window</b> | Last Ultrasonic reading |

#### The claim is deliberately a single atomic operation rather than a read followed by a write. Checking and reserving as two steps leaves the window in which two vehicles are given the same bay.

# Timers -

| Timer | Value | Bounds |
|---|---|---|
| T<sub>pad</sub> | 5 s | Time allowed for the vehicle to cross the pad |
| T<sub>tag</sub> | 20 s | Wait for a tag once the vehicle is positioned |
| T<sub>lane</sub> | 30 s | Wait for the lane to clear after a refusal |
| T<sub>barrier</sub> | 30 s | Wait for the vehicle to reach the barrier after it opens |
| T<sub>pass</sub> | 15 s | Wait for the beam to restore once broken |
| T<sub>settle</sub> | measured | Servo travel plus margin |
| T<sub>watch</sub> | 10 s | Object in the lane with no load event |

#### Values are provisional and are justified in the timing section of the entrance documentation, not here.

# 3. Transition Table -

| No. | Current | Event | Guard | Action | Next |
|---|---|---|---|---|---|
| T1 | <b>IDLE</b> | E1 | --- | Lane LED red; <b>peak := sample</b>; <b>pad_attempts := 0</b>; start T<sub>pad</sub> | <b>WEIGHING</b> |
| T2 | <b>IDLE</b> | E18 | --- | Notifying attendant; log <b>FAULT_WATCHDOG</b> | <b>OUT_OF_SERVICE</b> |
| T3 | <b>WEIGHING</b> | E2 | <b>peak ∈ [W_min, W_max] | LCD Stop At The Sign On Your Left; <b>position_attempts := 0</b> | <b>POSITIONING</b> |
| T4 | <b>WEIGHING</b> | E2 | <b>peak ∈ [W_min, W_max] | LCD Please Exit The Entrance; log <b>REJECTED_WEIGHT</b>; start T<sub>lane</sub>; reason <b>:= WEIGHT</b> | <b>REFUSED</b> |
| T5 | <b>WEIGHING</b> | E3 | <b>pad_attempts < 3</b> | <b>pad_attempts += 1</b>; LCD Drive Forward Slowly; restart T<sub>pad</sub> Peak is retained, not reset | <b>WEIGHING</b> |
| T6 | <b>WEIGHING</b> | E3 | <b>pad_attempts >= 3</b> | Notify attendant; log <b>FAULT_PAD</b> | <b>OUT_OF_SERVICE</b> |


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