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
| T7 | <b>POSITIONING</b> | E4 | --- | Position LED green; start T<sub>tag</sub> | <b>READING_TAG</b> |
| T8 | <b>POSITIONING</b> | E5 | <b>position_attempts < 5</b> | <b>position_attempts += 1</b>; LCD reposition instruction | <b>POSITIONING</b> |
| T9 | <b>POSITIONING</b> | E5 | <b>position_attempts >= 5</b> | LCD Unable To Position; notify attendant; log <b>FAULT_ALIGNMENT</b> | <b>OUT_OF_SERVICE</b> |
| T10 | <b>POSITIONING</b> | E9 | --- | Log <b>ABANDONED</b> (no UID); lane LED green | IDLE |
| T11 | <b>READING_TAG</b> | E6 | <b>claim succeeds</b> | Create session records (UID, timestamp, peak weight, status <b>PROCESSING</b>); trigger capture; <b>assigned_bay := n</b>; bay n FREE -> RESERVED; LCD Go To Bay n; driver LED yellow; command barrier open; start T<sub>barrier</sub> | <b>GRANTED</b> |
| T12 | <b>READING_TAG</b> | E6 | <b>claim fails</b> | Create session record (UID, timestamp, peak weight, status <b>REJECTED_FULL</b>); trigger capture; LCD Car Park Full | <b>REFUSED_FULL</b> |
| T13 | <b>READING_TAG</b> | E7 | --- | LCD No Tag Detected -- Please Exit; log <b>REJECTED_TAG</b>; start T<sub>lane</sub>; reason <b>:= UNREADABLE</b> | <b>REFUSED</b> |
| T14 | <b>READING_TAG</b> | E8 | --- | Log <b>ABANDONED</b> (no UID); lane LED green | <b>IDLE</b> |
| T15 | <b>GRANTED</b> | E11 | --- | Cancel T<sub>barrier</sub>; start T<sub>pass</sub> | <b>PASSING</b> |
| T16 | <b>GRANTED</b> | E8 | --- | Record status <b>:= ABANDONED</b> (record kept); bay n RESERVED -> FREE; command barrier close; lane LED green | <b>IDLE</b> |
| T17 | <b>GRANTED</b> | E13 | --- | Record status <b>:= ABANDONED</b> (record kept); bay n RESERVED -> FREE; command barrier close; lane LED green | <b>IDLE</b> |
| T18 | <b>PASSING</b> | E12 | --- | Command barrier close; start T<sub>settle</sub> | <b>CLOSING</b> | 
| T19 | <b>PASSING</b> | E14 | --- | Hold the barrier open; notify attendant; log <b>FAULT_CLEARANCE</b> | <b>OUT_OF_SERVICE</b> |
| T20 | <b>CLOSING</b> | E15 | --- | Driver LED red; LCD default; lane LED green; log <b>ADMITTED</b>; hand the session to the parking phase | <b>IDLE</b> |
| T21 | <b>REFUSED</b> | E9 | --- | Lane LED green; LCD default | <b>IDLE</b> |
| T22 | <b>REFUSED</b> | E10 | --- | Notify attendant | <b>OUT_OF_SERVICE</b> |
| T23 | <b>REFUSED_FULL</b> | E16 | <b>vehicle still at the stop window</b> and <b>claim succeeds</b> | <b>assigned_bay := n</b>; bay n FREE -> RESERVED; record status <b>:= PROCESSING</b>; LCD Go To Bay n; driver LED yellow; command barrier open; start T<sub>barrier</sub> | <b>GRANTED</b> | 
| T24 | <b>REFUSED_FULL</b> | E8 | --- | Record status <b>:= ABANDONED</b> (record kep); lane LED green | <b>IDLE</b> |
| T25 | <b>OUT_OF_SERVICE</b> | E17 | Release any reservation still held; reset both counters; command barrier close; LCD default; lane LED green | <b>IDLE</b> |

## T17 ans T19 are the two worth reading twice

#### T17 releases a reservation for a vehicle that was granted entry and never arrived. Without it, every abandoned approach permanently costs the car park one bay -- four of these and the car park is full with nothing in it.

#### T19 is the one transition that does not close not the barrier. Something is standing in the beam, and the safe response to an obstruction is to stop, not to complete the motion. Every other fault path closes; this one holds open and calls a person.

## Unexpected events -

#### Filling every state * event cell produce a 10 * 16 grid, most of it noise. The policy instead: 

#### <u>Any event not listed above is ignored and logged. It does not change state.</u>

#### four cells are listed because ignoring them silently would be wrong -

| Current | Event | Handling |
|---|---|---|
| <b>GRANTEd</b>, <b>PASSING</b>, <b>CLOSING</b> | E6 <b>tag_read</b> | Ignored. a second tag presented while a vehicle is passing must not start a new entry sequence. |
| <b>CLOSING</b> | E11 <b>beam_broken</b> | Not handled here. The Barrier Interlock on the ESP32-S3 holds the close while the beam is broken; this machine stays in CLOSING and the close completes when the beam restores. This is invariant 5, and it is enforced one layer below. |
| <b>READING_TAG</b> | E6 with a UID already held | Ignored. The reader re-polls the same tag many times a second; only the first read of a cycle creates a record. |
| any | Camera fault | Clears <b>IMAGE_AVAILABLE</b> immediately, in any state. Does not change state.

### The grid was checked cell by cell. The document records only the cells whose answer is not "ignore".

# 4. Diagram -

<p align="center">
    <img src="./Entrance_Phase_State_Machine.png" alt="System Architecture" width="800">
</p>

# 5. Invariants -

### True in every state, at all times :

#### 1. The barrier opens only when a bay is <b>RESERVED</b> for the vehicle at the gate.
#### 2. At most one vehicle is processed at the gate at any movement, and the lane signal LED is red for the whole of that time.
#### 3. <b>FREE -> RESERVED</b> is the only entry into <b>RESERVED</b>, and only this phase commands it.
#### 4. No session record exist without a tag UID.
#### 5. The barrier never closes while the clearance beam is broken - enforced by the Barrier, Interlock on the ESP32-S3, not by this machine.
#### 6. Leaving GRANTED, PASSING or REFUSED_FULL without reaching CLOSING releases the reservation. T19 is the one path where the release is deferred -- the vehicle is stuck in the beam and may yet park, so the reservation is held until the attendant clears the fault and T25 releases it.
#### 7. A session record is created at the tag read and is never deleted. An abandoned or rejected entry is a status change, not a deletion.
#### 8. Every state has a bounded wait except three, which are unbounded by design:
####        -> <b>IDLE</b> -- the idle poll. A car park with no cars waits forever, correctly.
####        -> <b>OUT_OF_SERVICE</b> -- a fault hold must require a person. A timeout here would return a broken lane to service.
####        -> <b>REFUSED_FULL</b> -- resolves only when a bay frees or the driver leaves. Both are external.

#### Invariant 8 replaces the simpler claim that every state except IDLE has a timeout. That claim is false, and the three exceptions are the interesting part of the machine rather than an oversight.

# 6. The Barrier Interlock (ESP32-S3) -

#### a two-state machine on the controller, with no knowledge of bays, tags or sessions. 

| State | Meaning |
|---|---|
| <b>CLOSED_PERMITTED</b> | The clearance beam is unbroken. A close command from the Pi is executed. |
| <b>CLOSED_HELD</b> | The beam is broken. A close command is accepted and held, not executed. |

| Current | Event | Action | Next |
|---|---|---|---|
| <b>CLOSED_PERMITTED</b> | <b>beam_broken</b> | If a close is in progress, stop and reverse to open | <b>CLOSE_HELD</b> |
| <b>CLOSE_HLED</b> | <b>beam_restored</b> | Execute any held close command | <b>CLOSE_PERMITTED</b> |

#### It exists for one reason: the serial round trip to the Pi is roughly 10 ms typical and 50 ms worst case. a barrier that begins closing and waits for the Pi to tell it to stop has already travelled. The rule is physical safety, so it lives on the board that owns the pin.

# Failure and degraded behaviour -

| Failure | Detection | Class | Response | Entry still possible? |
|---|---|---|---|---|
| HX711 no response | DOUT never goes low within 200 ms | Hard | <b>OUT_OF_SERVICE</b> | No |
| Load cell gauge open | Reading pinned at the rail across N samples | Hard | <b>OUT_OF_SERVICE</b> | No |
| Ultrasonic dead | <b>pulseIn</b> returns 0 across N polls. The lane has a far wall, so a working sensor always returns something -- repeated zeros are a fault, not an empty lane | Hard | <b>OUT_OF_SERVICE</b> | No |
| Clearance beam dead | Reads broken with the lane confirmed empty, or never breaks on a pass teh ultrasonic confirms | Hard | <b>OUT_OF_SERVICE</b>, barrier held open | No |
| RC522 | Version register returns 0*00 or 0*FF instead of 0*91 or 0*92 | Hard | <b>OUT_OF_SERVICE</b> | No |
| Camera | Capture error or no frame | Recoverable | <b>IMAGE_AVAILABLE := false</b>; record flagged <b>IMAGE_UNKNOWN</b> |
| Servo | Not detectable. The servo is open-loop with no position feedback, so E15 is an assumption, not a confirmation | --- | Inferred only: commanded open and the beam never breaks -> T17. A limit switch on the barrier arm is what would make it measurable | --- |
| Power loss | Not detectable in software. There is no voltage-sense line on the backup battery | --- | On restore the barrier position is unknown: command close, reinitialise, enter IDLE | After reinit |

#### <b>Fail safe, not fail silent.</b> A dead sensor must never read as "all clear". This is why the ultrasonic and the clearance beam both have explicit dead-sensor detection rather than relying on the absence of a reading, and why E15 is marked as an assumption rather than quietly treated as confirmation.

#### The last two rows are the honest limits of the current build. Both are one wire away from being measurable -- a limit switch and a voltage divider -- and both are listed as open hardware decisions rather than presented as handled.

# 8. Interaction With Other Machines -

| This machine | Transition | Causes |
|---|---|---|
| <b>READING_TAG -> GRANTED</b> | T11 | Bay n: <b>FREE -> RESERVED</b>. Session record created, status <b>PROCESSING</b> |
| <b>READING_TAG -> REFUSED_FULL</b> | T12 | Session record created, status <b>REJECTED_FULL</b>. No bay change |
| <b>GRANTED -> IDLE</b> on abandonment or timeout | T16, T17 | Bay n: <b>RESERVED -> FREE</b>. Record status -> <b>ABANDONED</b> |
| <b>REFUSED_FULL -> GRANTED</b> | T23 | Triggered by the bay machine reporting any bay -> <b>bay -> FREE</b>. Bay n: <b>FREE -> RESERVED</b> |
| <b>REFUSED_FULL -> IDLE</b> | T24 | Record status -> <b>ABANDONED</b>. No bay change |
| <b>CLOSING -> IDLE</b> | T20 | Session handed to the parking phase. Bay n stays RESERVED until the parking phase sees the vehicle arrive |
| <b>Any -> OUT_OF_SERVICE</b> | T2, T6, T9, T19, T22 | No bay change. Any reservation held at the time is released by T25 on recovery | 