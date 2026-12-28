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