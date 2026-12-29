# Fault Report -- Entrance Phase

## Scope --

### This document says how each fault is detected and what the driver sees. It does not restart the fault classes, responses or state transitions -- those are in s7 of the state machine report, which this document is the detail behind.

### Three things live here and nowhere else:

###     -> the actual check for each component: what is read, how often, and what distinguishes a fault from a legitimate absence.
###     -> the startup self-test, which decides whether the lane is offered at all
###     -> the fault code catalogue that the <b>FAULT <device>,<code></b> frame in the communication protocol refers to but never enumerates.

### Throughout, Controller is the ESP32-S3 and Pi is the Raspberry Pi 3 Model B+.

<hr>

# The Principal --

### <b>Fail safe, not fail silent. A dead sensor must never read as "all clear"</b>.

### This is not a slogan; it is the reason several of the checks below exist. Two places in the entrance phase treat "nothing detected" as a clear lane -- <b>Lane Clear Within 30 s?</b> and the stop-window check -- and "nothing detected" is exactly what a dead ultrasonic returns. Without an explicit dead-sensor test, a failed sensor would read as a clear lane and the gate would admit the next vehicle into an occupied one.

### Every check below is written so that silence is a fault, not a pass.

# The the classes -

| Class | Meaning |
|---|---|
| Recoverable | The system retries. The lane stays in service while it tries, and may self-clear |
| Hard | The lane is withdrawn from service. Only a person clears it |

### This is exactly one recoverable fault in the entrance phase that lets a vehicle through -- the camera. Every component the controller owns is one the lane cannot run without, so every controller-side fault is hard. That asymmetry is deliberate and it is why the protocol has no per-device severity feild: severity is a property of which link the fault arrived on.

<hr>

# 1. Detection Catalogue -

## Load cell

| Mode | The check | Why it distinguishes |
|---|---|---|
| Gauge open or disconnected | Raw 24-bit value sits at <b>0x000000</b> or <b>0xFFFFFF</b> across 16 consecutive samples | A live gauge under no load still reads noise around the tare point. A rail-pinned value is not a light load, it is no bridge at all. 16 samples at 80 SPS is 200 ms |
| Zero drift at startup | Tare result outside ±2 % of the stored calibration zero | Temperature and creep move the zero slowly. A large step means the plate is fouled or the cell is damaged |

### Drift is the one recoverable load-path fault: re-tare up to 3 times, then escalate. Gauge-open is hard immediately -- there is nothing to retry.

# HX711 amplifier 

### The check: DOUT should fall when a conversion is ready. At 80 SPS one is ready every 12.5 ms. If DOUT never goes low within 200 ms -- sixteen missed conversions -- the amplifier is dead, unpowered, or its clock line is shorted. 

### Why this is a different fault from the load cell. The two fail in opposite directions and must not share a code. A dead amplifier is silent: no conversion ever becomes ready. A dead gauge is lound: conversions arrive on schedule, pinned at a rail. Treating them as one fault would mean replacing the wrong part.

# Ultrasonic -- HC-SR04P

| Mode | The check |
|---|---|
| No echo | <b>pulseIn</b> returns 0 across 5 consecutive polls |
| Frozen reading | The value is identical across 5 consecutive polls while a <b>LOAD,ON</b> event has occurred |

### Why "no echo" needs the far wall. A zero return is ambiguous on its own: it means wither a dead sensor or nothing within range. The lane resolves it geometrically -- the lane has a far wall at a known distance, so a working sensor always returns something. Repeated zeros are therefore a fault, not an empty lane. This is the single most important sentence in the document, because it is what converts an ambiguous reading into a safe one.

### The frozen-reading test catches the other failure the first one misses: a sensor that has latched its last value. A latched reading of "in the window" would hold the gate open on an empty lane forever, and no zero-return test would evr fire.

# RFID reader -- RC522

### The check: read <b>VersionReg</b>. A working module returns 0x91 [v1.0] or 0x92 [v2.0]. <b>0x00</b> or <b>0xFF</b> means the SPI link is dead or the module is unpowered -- those are the values a floating MISO line produces, not values the chip emits.

### Checked at startup, and again after three consecutive failed read attempts during a cycle.

### Note that a reader which answers correctly but reads no tag is not a fault. That is <b>REJECTED_TAG</b>, a normal lane outcome -- the driver may have no tag, or a tag on metal. The version register is what separates "the reader is broken" from "there was nothing to read".

# IR clearance beam

| Mode | The check |
|---|---|
| Stuck broken | Reads broken while the lane is confirmed empty -- no load on the pad and the ultrasonic reading beyond the stop window |
| Never breaks | No break recorded during a passage the ultrasonic confirmed |

### a beam fault holds the barrier open. Every other hard fault closes the barrier before withdrawing the lane. This one must not, because the beam is the input the close interlock depends on, and a close commanded without a trustworthy beam is a close that could land on a vehicle. The barrier stays up until a person clears it.

# LCD -- 16x2 via PCF8574

### The check : the backpack either achnowledge its address (0x27) on the I<sub>2</sub>C bus or it does not. Probed at startup and after any write that fails to ACK.

### Why a dead screen is a hard fault. It endangers nobody, but it removes the only written channel to the driver -- no position instruction, no bay number, no reason for a refusal. A barrier that opens and closes with no explanation is worse than a lane that is plainly out of service.

# Camera -- Pi side, Link 3

### The check : the camera process reports a capture error or returns no frame, as <b>{"ok":false,..}</b> on the socket.

### The only recoverable fault that still admits a vehicle. Clears <b>IMAGE_AVAILABLE</b>, flags the session record <b>IMAGE_UNKNOWN</b>, and the entry continues. This is legitimate because the image is evidence after the fact, not a precondition: no decision in the state machine reads it, and the barrier never waits on it.

# Serial link -- Link 1

### Detection and behaviour are in §1.4 of the communication protocol report. In summary: retry exhaustion at ~300 ms sets a link suspect flag, no traffic in either direction for 1 s declares link loss, and the barrier is never auto-closed on link loss.

### The important interaction with this document: a dead link is not a device fault. A device is declared faulty only by an explicit <b>FAULT</b> frame, which by definition arrived over a working link

<hr>

# 2. Undetectable Faults -

### Started plainly, because a fault report that claims full coverage is not credible.

| Components | Why it cannot be detected | What would make it measurable |
|---|---|---|
| Barrier servo | Open-loop. No position feedback of any kind, so <b>SERVO,SETTLED</b> is an assumption that the settling time has elapsed, not a confirmation of arrival. | A limit switch on the barrier arm, one per end of travel |
| Lane signal LED | an LED failed open is indistinguishable from an LED commanded off. | Current sensing on the LED line |
| Driver status LED | As above | As above |
| Power loss | No voltage-sense line on the backup battery. Software cannot see the rail at all | A divider to an ADC pin -- GPIO 1 or 2 are free |

### The servo is partially inferable. Commanded open, and the clearance beam never breaks within T<sub>barrier</sub> -> either the barrier did not lift or the driver did not move. The gate cannot tell which, which is why that path releases the reservation and resets rather than declaring a servo fault.

### Of the two LED faults, only one matters. The driver status LED duplicates information the LCD also carries in words, so its failure degrades the experience. The lane signal LED does not: its whole job is to be visible from further back than the LCD is readable, and nothing else carries that message. It is the one undetectable failure in the system with a real consequence -- a second driver entering a lane that is already in a session -- and the watchdog is what catches the result.

<hr>

# 3. Startup Self-Test -

### Run before <b>IDLE</b> is entered. The lane is not offered until every check passes. Any failure enters <b>OUT_OF_SERVICE</b> directly.

| # | check | Pass condition |
|---|---|---|
| 1 | RC522 version register | <b>0x91</b> or <b>0x92</b> |
| 2 | PCF8574 baddress probe | ACK at <b>0x27</b> |
| 3 | HX711 responding | DOUT goes low within 200 ms |
| 4 | Load cell tare | Within ±2 % of the stored calibration zero |
| 5 | Ultrasonic | Returns a distance consistent with the far wall, not 0 |
| 6 | Clearance beam | Reads clear with the lane empty |
| 7 | Barrier | Commanded closed, settling time elapsed -- assumed, not verified |

### Check 7 is listed with its limitation rather than omitted. a self-test that silently reports a pass it cannot verify is exactly the fail-silent behaviour this document exists to prevent.

### The Pi runs checks 1-7 by commanding the controller and reading the replies, so a successful self-test also proves Link 1 is working. That is deliberate: it means there is no state in which the lane is in service but the link has never been exercised.

<hr>

# 4. Fault Code Catalogue -

### The code carried by <b>FAULT,<device>,<code></b> on Link 1.

| Device | Code | Meaning | Class |
|---|---|---|---|
| <b>HX711</b> | <b>NORESP</b> | DOUT never low within 200 ms | Hard |
| <b>HX711</b> | <b>RAIL</b> | Reading pinned at <b>0x000000</b> or <b>0xFFFFFF</b>, 16 samples | Hard |
| <b>HX711</b> | <b>TARE</b> | Tare outside tolerance after 3 attempts | Hard (after retries) |
| <b>RC522</b> | <b>MOVER</b> | Version register returned <b>0x00</b> or <b>0xFF</b> | Hard |
| <b>RC522</b> | <b>NOCOMM</b> | Three consecutive failed read attempts | Hard |
| <b>USOUND</b> | <b>NOECHO</b> | Zero return across 5 polls | Hard |
| <b>USOUND</b> | <b>FROZEN</b> | Reading unchanged across 5 polls despite a load event | Hard |
| <b>BEAM</b> | <b>STUCKBRK</b> | Reads broken with the lane confirmed empty | Hard -- barrier held open |
| <b>BEAM</b> | <b>NOBREAK</b> | No break during a confirmed passage | Hard -- barrier held open |
| <b>LCD</b> | <b>NOACK</b> | PCF8574 did not acknowledge <b>0x27</b> | Hard |

### The camera has no code on this link: it is on Link 3 and reports as JSON.

<hr>

# 5. What The Driver Sees -

### Every message fits a 16x2 display. Line 1 is the state. line 2 is the instruction.

| Situation | Line 1 | Line 2 |
|---|---|---|
| Self-test running | <b>Lane Starting Up</b> | <b>Please Wait</b> |
| Any hard fault, attendant called | <b>Lane Out Of Use</b> | <b>Staff Notified</b> |
| Tare retry in progress | <b>Lane Calibrating</b> | <b>Please Wait</b> |
| Pad retry | <b>Move Forward</b> | <b>Drive Slowly</b> |
| Unable to position after 5 attempts | <b>Cannot Position</b> | <b>Staff Notified</b> |

### The driver is never told which component failed. "HX711 no response" tells a driver nothing they can act on, and a lane that displays part numbers reads as broken rather than maintained. The device and code go to the attendant and the lane event log; the driver gets the state and one instruction.

<hr>

# 6. Recovery -

| Fault | Cleared by |
|---|---|
| Tare drift | A successful re-tare within tolerance |
| Camera | A successful capture; <b>IMAGE_AVAILABLE</b> returns to true |
| Link suspect | Any frame acked before the 1 s link-loss timer expires |
| Link loss | Traffic resuming, followed by <b>SYNC</b> and a <b>STATE</b> reply |
| every hard fault | <b>staff_clear</b> -- the attendant clears the fault and confirms the lane is empty, then the startup self-test runs again |

### Recovery from a hard fault re-runs the self-test. It does not simply return to <b>IDLE</b>. The attendant's confirmation says the lane is empty; the self-test says the hardware works. Both are needed, and assuming the second from the first is how a lane returns to service still broken.

### No hard fault clears on a timer. A timeout that returns a broken lane to service is worse than no recovery at all, because it converts a visible fault into an intermittent one.