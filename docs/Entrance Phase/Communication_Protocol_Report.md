# Communication Protocol Report 

## Overview -

### Three links carry every message in this phase :

| No. | Link | Physical | Role |
|---|---|---|---|
| 1 | Raspberry Pi <--> ESP32-S3 | USB serial (CDC) 115200 8N1 | Commands down, events up. The only link between the two boards |
| 2 | ESP32-S3 <--> components | SPI, I<sup>2</sup>C, digital, PWM | Device-level buses |
| 3 | Pi orchestrator <--> Pi camera process | Unix domain socket | keep a camera stall out of the control loop |

### Link 1 is the one that needs a designed protocol. Links 2 and 3 use published or trivial interfaces and are documented for completeness.

# Link 1 - Pi <--> Controller

## 1.1 Physical and framing -

| Property | Value | Why |
|---|---|---|
| Transport | USB serial, natice USB-CDC on the ESP32-S3 | One cable for power, data and reflashing. No USB-to-UART bridge chip in the path |
| Baud | 115200 | ~11,520 B/s; a 40-byte frame takes = 3.47 ms |
| Format | 8N1, no flow control | Frames are short; no buffer pressure at this rate |
| Encoding | ASCII, line-oriented | Readable in a serial monitor with no decoder |

### Why ASCII and not binary. Binary would be perhaps four times smaller. At 115200 baud with a few frames per second, that saving is worth nothing, and it costs the ability to open a serial monitor during a demo and read what the system is saying. For a bench system, debuggability beats effciency - and the bandwidth headroom makes it a free choice rather than a compromise.

### Note on the DevKitC-1. The board expose two USB ports: The native USB-CDC port on the chip and a USB-to-UART bridge. This protocol uses the native port. The bridge port stays available for flashing and for watching the boot log while the protocol link is in use -- which is worth having, because a frame-level bug and a boot-loop look alike on one port. 

# 1.2 Frame format -

## #<seq>,<VERB>[,<arg>...]*<chk>\n

| Field | Format | Notes |
|---|---|---|
| <b>#</b> | literal | Start delimiter. Anything before it is discarded. |
| <b>seq</b> | 001-999, zero-padded decimal | Wraps at 999. Matches a reply to its command and detects duplicates. |
| <b>VERB</b> | 3-6 uppercase letters | Message type |
| <b>args</b> | comma-separated, no spaces | Verb-specific |
| <b>*</b> | literal | End of checksummed region |
| <b>chk</b> | 2 uppercase hex digits | XOR of every byte between <b>#</b> and <b>*</b>, exclusive |
| <b>\n</b> | 0*0A | Terminator |

### Two sequence spaces, one per direction. The Pi and the controller each keep their own counter, and a reply echoes the sequence number of the frame it answers. Without this, an ACK is ambiguous whenever both sides have a frame in flight. Duplicate detection is therefore also per-direction: each side remembers the last sequence number it acted on from the other.

### Escaping. Four characters are reserved and are escaped with a backslash wherever they appear inside an argument: <b>\, \'#', \'*', \'\'</b>. The delimiters matter as much as the separator -- an unescaped * inside LCD text would end the checksummed region early and the frame would parse as valid with the wrong payload.

### The XOr-between-delimiters checksum is the NMEA 0183 scheme. Worth naming in the report, because adopting an established format rather than inventing one is itself a defensible decision.

## Examples :

|---|---|
| '#'001,LED,LANE,RED*05 | Pi --> Ctl |
| '#'001,ACK*54 | Ctl --> Pi |
| '#'118,LOAD,ON*3F | Ctl --> Pi |
| '#'118,ACK*5D | Pi --> Ctl |
| '#'119,LOAD,OFF,1420*5B | Pi --> Ctl |
| '#'119,ACK*5C | Pi --> Ctl |
| '#'120,DIST,14*3C | Ctl --> Pi |
| '#'002,LCD,ENT,Go To Bay 3*50 | Pi --> Ctl |
| '#'002,ACK*57 | Ctl --> Pi |
| '#'003,SERVO,ENT,OPEN*09 | Pi --> Ctl |
| '#'003,NAK,BUSY*6A | Ctl --> Pi |
| '#'121,TAG,ENT,A42F9103*19 | Ctl --> Pi |
| '#'122,BEAM,ENT,BROKEN*56 | Ctl --> Pi |
| '#'123,FAULT,HX711,NORESP*64 | Ctl --> Pi |
| '#'004,SYNC*1F | Pi --> Ctl |
| '#'004,STATE,BARRIER=CLOSED,LANE=RED,DRIVER=RED,BEAM=CLEAR,PEAK=0*74 | Ctl --> Pi |

# 1.3 Message catalogue - entrance phase 

## Pi --> Controller (commands)

| Verb | Args | Effect |
|---|---|---|
| <b>LED</b> | <b>LANE</b>, <b>RED/GREEN</b> | Set the lane signal LED |
| <b>LED</b> | <b>DRIVER</b>, <b>RED/YELLOW/GREEN/OFF</b> | Set the driver status LED |
| <b>LCD</b> | <b>ENT</b>, <b><text></b> | Write the entrance screen. Text <= 32 chars (16*2), reserved characters escaped |
| <b>SERVO</b> | <b>ENT</b>, <b>OPEN/CLOSE</b> | Command the barrier. A <b>CLOSE</b> is held by the controller while the beam is broken |
| <b>TARE</b> | --- | Zero the HX711 |
| <b>PEAK</b> | <b>CLEAR</b> | Discard the running peak. Sent once per cycle, on lane reset -- not between pad retries |
| <b>CFG</b> | <b><param></b>, <b><values></b> | Set a threshold, (e.g. <b>CFG,LOAD_TRIG,250</b>) | 
| <b>SYNC</b> | --- | Request full device state. Used after a Pi restart or a link recovery |
| <b>PING</b> | --- | Liveness check. The ACK is the reply |


## Controller --> Pi (events)

| Verb | Args | Meaning | State machine event |
|---|---|---|---|
| <b>LOAD</b> | <b>ON</b> | A sample crossed the arrival threshold | E1 <b>load_detected</b> |
| <b>LOAD</b> | <b>OFF</b>, <b><peak_g></b> | Samples returned below the threshold. Carries the running peak | E2 <b>load_cleared</b>, and the peak itself |
| <b>DIST</b> | <b><cm></b> | Ultrasonic reading, on any zone change | E4 / E5/ E8 -- see below |
| <b>TAG</b> | <b>ENT</b>, <b><uid, hex></b> | Tag read at the entrance reader | E6 <b>tag_read</b> |
| <b>BEAM</b> | <b>ENT</b>, <b>BROKEN</b> | Clearance beam interrupted | E11 <b>beam_broken</b> |
| <b>BEAM</b> | <b>ENT</b>, <b>CLEAR</b> / <b>CLEAR</b> | Clearance beam restored | E12 <b>beam_restored</b> |
| <b>SERVO</b> | <b>ENT</b>, <b>SETTLED</b> | Close commanded and the settling time has elapsed | E15 <b>close_settled</b> |
| <b>WGT</b> | <b><grams></b> | Instantaneous reading, for calibration and bench work | none, by design |
| <b>FAULT</b> | <b><device>,<code></b> | Device unavailable | none -- drives the Pi straight to <b>OUT_OF_SERVICE</b> |
| <b>BOOT</b> | <b><fw></b> | Controller started or reset | none -- triggers <b>SYNC</b> | 

### That last column is the point of the document. Every state machine event has exactly one protocol message that produces it, and every message maps to a state machine event or is explicitly marked as feeding one. A message with no event is dead protocol; an event with no message is a transition nothing can trigger. Both are bugs, and the table is how you find them.

## Two entrance events have no message, deliberately :

| Event | Source | Why not on this link |
|---|---|---|
| E9 <b>spot_reserved</b>, E10 <b>no_spot_free</b>, E14 <b>spot_became_free</b> | Pi- internal | Spot state lives on the Pi. These never cross the link. |
| E15<b>staff_clear</b> | Operator | Out of band |

# 1.4 Reliability 

| Mechanism | Rule |
|---|---|
| Acknowledgement | Every frame is acked. <b>#<seq>,ACK*xx</b> or <b>#>seq, NAK, <reason>*xx</b>. |
| Command timeout | 100 ms. No ack --> retransmit with the same <b>seq</b>. |
| Retry limit | 3. Then the Pi raises <b>Fault</b> internally and marks the device unavailable |
| Duplicate detection | A receiver that sees a <b>seq</b> it has already acted on re-acks without acting again. |
| Checksum failure | Silently dropped. The sender's timout handles it -- a NAL on a corrupt frame is unsafe, because the <b>seq</b> field may itself be corrupt. |
| Event delivery | Arduino retransmit an unacked event up to 3 times at 100 ms. Events are the directionthat matters; a lost <b>TAG</b> is a car that never gets in. |

## Link loss -- no trafic in either direction for 1 second:

| Barrier position when the link drops | Arduino does |
|---|---|
| Closed | Stays closed. LED red, screen <b>Out of Service</b>. |
| Open | Stays open. LED red, screen <b>Out of Service</b>. |

### The barrier is never auto-closed on link loss. A closed barrier with no controller is an inconvenience; a barrier that closes on a car that may be underneath it is damage. The Arduino's own clearance-beam reflex is unaffected by thelink state, so if the car does pass, the barrier still closes correctly.

### On restore, the Pi sends <b>SYNC</b> and rebuilds its picture from the Arduino's reply rather than assuming its pre-loss state still holds.

# 1.5 Timing budget 

| Step | Time |
|---|---|
| 40-byute frame on the wire at 115200 | = 3.5 ms. |
| Arduino parse and act | < 1 ms |
| Ack frame back | = 2 ms. |
| Pi scheduling jitter (non-realtime Linux) | 1-20 ms, occasionally more |
| round trip, typical | = 10 ms |
| Round trip, worst observed case to budget for | = 50 ms. |

### This table is whi the ownership documents put two reflexes on the Arduino. A barrier closing at servo speed, or a carriage at 150 mm/s, moves a real distance in 50 ms. A stop that waits for this link is not a stop.
### Everything else in the entrance phase tolerates 50 ms comfortably -- a driver does not notice an LED changing a twentieth of a second late.

### Three documents, one claim, measured here. That cross-reference is worth making explicit in the text.

# Link 2 -- Arduino <--> components

| Component | Bus | Settings | Notes |
|---|---|---|---|
| RC522 (entrance, 1 of 6) | SPI mode 0 | 1 MHz, CS per device, RST shared | Clock reduced from 4 MHz for cable length -- see below |
| LCD screen | I<sup2</sup>>C | 100 kHz, address 0x27 (PCF8574 backpack) | Pins 20/21 on the Mega |
| HX711 | Propritary 2-wire | 10 SPS, 24-bit, gain 128 | Clock bit-banged; not SPI despite appearances |
| HC-SR04 ultrasonic | Digital | 10 µs trigger pulse; echo width % 58 = cm. | Blacking read = 25 ms worst case |
| Serco | PWM | 50 Hz, 1.0-2.0 ms pulse | Hardware timer, not <bdelay()</b> |
| IR clerance beam | Digital | Active low, interrupt on change | Interrupt, not pulled -- that is the reflex |

### On the 1 MHz SPI clock. Six readers spread across an 800 mm deck means runs of 400 mm or more on jumper wire. SPI reliability falls off with cable length long before the pin count becomes a problem. 1 MHz is still roughly a hundred times faster than the data demands. Lowering the clock is the cheapest mitigation; ribbon cable with interleaved ground is the next if it istn't rnough.

### On the beam being an interrupt. Everything else here is polled in the main loop. The beam is the one input whose latency is part of a safety guarantee, so it gets an interrupt and the main loop never touches it. The protocol document is the right place to say so, because "interrupt, not polled" is a communication decision, not a wiring one.


# Link 3 -- Pi orchestrator <--> camera process

| Property | Value |
|---|---|
| Transport | Unix domain socket, <b>/run/parking/camera.sock</b> |
| Encoding | One JSON object per line |
| Processes | Orchestrator (control) and camera (OpenCV) run separately |