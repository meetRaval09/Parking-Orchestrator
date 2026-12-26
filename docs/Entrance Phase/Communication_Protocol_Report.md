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

### <b>DIST</b> carries centimetres, not a verdict. The controller reports the raw distance and the Pi decides which xone it falls in, producing E4 <b>vehicle_in_window</b>, E5 <b>vehicle_outside_window</b> or E8 <b>stop_window_cleared</b>. The threshold lives on the Pi alone. If the controller also judged "in the window", the number would exist in two places and could disagree after a <b>CFG</b> that reached only one of them.

### <b>SERVO ... SETTLED</b> is an assumption, not a confirmation. The MG90S is open-loop with no position feedback, so the controller cannot know the barrier arrived. The frame means only that a close was commanded and the settling time has passed. The ownership and state machine documents say the same, and this is the document where it would be easiest to quietly imply otherwise. a limit switch on the barrier arm is what would turn this into a real confirmation.

### <b>FAULT</b> is always hard on this link. Every device the controller owns is one the lane cannot run without, so any <b>FAULT</b> takes the lane out of service. The one recoverable fault in the system -- the camera -- is on the Pi and reaches the orchestrator over Link 3, never over this one.

### <b>That last column is the point of the document</b>

### Every state machine event that crosses this link has exactly one protocol message that produces it, and every message maps to an event or is explicitly marked as producing none. A message with no event is dead protocol; an event with no message is a transition nothing can trigger. Both are bugs, and the table is how you find them.

## Events with no message, deliberately :

| Event | Source | Why not on this link |
|---|---|---|
| E3 <b>pad_timer_expired</b> | Pi- timer | T<sub>pad</sub> runs on the Pi, started by <b>LOAD,ON</b> |
| E7 <b>tag_timer_expired</b> | Pi- timer | T<sub>tag</sub> runs on the Pi |
| E9 <b>lane_cleared</b> | Pi, derived | Pad and stop window both clear -- the conjunction of <b>LOAD,OFF</b> and a <b>DIST</b> beyond the window. Neither sensor can answer it alone |
| E10 <b>lane_clear_timer_expired</b> | Pi- timer | T<sub>lane</sub> |
| E13 <b>barrier_timer_expired</b> | Pi- timer | T<sub>barrier</sub>, started when <b>SERVO,OPEN</b> is acked |
| E14 <b>passage_timer_expired</b> | Pi- timer | T<sub>pass</sub> started by <b>BEAM,BROKEN</b> |
| E16 <b>bay_became_free</b> | Pi- internal | Bay state lives on the Pi and never crosses the link |
| E17 <b>staff_clear</b> | Operator | Out of band |
| E18 <b>watchdog_expired</b> | Pi- timer | Measured against <b>DIST</b> with no <b>LOAD,ON</b> |

### Seven of the nine are timers. That is the shape you want: the controller reports what the world did, and every deadline is judged by the side that owns the decision.

# 1.4 Reliability 

| Mechanism | Rule |
|---|---|
| Acknowledgement | Every frame is acked. <b>#<seq>,ACK*xx</b> or <b>#<seq>, NAK, <reason>*xx</b> |
| Command timeout | 100 ms. No ack --> retransmit with the same <b>seq</b>. |
| Retry limit | 3. Then the sender declares the link suspect, not the device -- see below |
| Duplicate detection | A receiver that sees a <b>seq</b> it has already acted on re-acks without acting again. |
| Checksum failure | Silently dropped. The sender's timout handles it -- a NAK on a corrupt frame is unsafe, because the <b>seq</b> field may itself be corrupt. |
| Event delivery | The controller retransmit an unacked event up to 3 times at 100 ms. Events are the direction that matters; a lost <b>TAG</b> is a car that never gets in. |

### Retry exhaustion and link loss are the same failure, 700 ms apart. Three retries at 100 ms exhaust at ~300 ms; the link-loss timer below fires at 1 s. Rather than have the Pi blame a device for what is actually a dead cable, retry exhaustion sets a link suspect flag and the Pi loss rule takes over. A device is only declared faulty by an explicit <b>FAULT</b> frame, which by definition arrived over a working link.

## Link loss -- no trafic in either direction for 1 second:

| Barrier position when the link drops | Controller does |
|---|---|
| Closed | Stays closed. Lane LED red, driver LED red, LCD <b>Out of Service</b>. |
| Open | Stays open. Lane LED red, driver LED red, LCD <b>Out of Service</b>. |

### The barrier is never auto-closed on link loss. A closed barrier with no controller is an inconvenience; a barrier that closes on a car that may be underneath it is damage. The controller's own clearance-beam interlock is unaffected by link state, so if the car does pass, the barrier still closes correctly.

### On restore the Pi sends <b>SYNC</b> and rebuilds its picture from the <b>STATE</b> reply rather than assuming its pre-loss state still holds. <b>STATE</b> reports barrier position as commanded, lane and driver LED colours, beam state and the running peak, as <b>KEY=VALUE</b> pairs. Barrier position is what was last commanded, not what was measured, for the reason given under <b>SERVO ... SETTLED</b>.

# 1.5 Timing budget 

| Step | Time |
|---|---|
| 40-byute frame on the wire at 115200 | 3.47 ms. |
| Controller parse and act | < 1 ms |
| Ack frame back | = 2 ms. |
| Pi scheduling jitter (non-realtime Linux) | 1-20 ms, occasionally more |
| Round trip, typical | = 10 ms |
| Round trip, worst case to budget for | = 50 ms. |

### This table is why the ownership documents put two reflexes on the controller. A barrier moving at servo speed covers a real distance in 50 ms, and an obstruction does not wait for a round trip. A stop that waits for this link is not a stop.
### Everything else in the entrance phase tolerates 50 ms comfortably -- a driver does not notice an LED changing a twentieth of a second late.

### Three documents, one claim, measured here.

# Link 2 -- Controller <--> components

| Component | Bus | Settings | Notes |
|---|---|---|---|
| RC522 (entrance, 1 of 6) | SPI mode 0 | 1 MHz, CS per device, RST shared | 3.3 V native -- no level shifter in this path. Clock reduced from 4 MHz for cable length, see below |
| LCD 16*2 | I<sup2</sup>>C | 100 kHz, address 0x27 (PCF8574 backpack) | Backpack is 5 V, so a BSS138 converter sits on SDA and SCL. ESP32-S3 I<sub>2</sub>C pins are assignable -- the chosen pair is in the pin map, not fixed as on the Mega |
| HX711 | Propritary 2-wire | 80 SPS (RATE tied high), 24-bit, gain 128 | Clock bit-banged; not SPI despite appearances. 10 SPS is too slow to catch the peak of a rolling pass |
| HC-SR04P ultrasonic | Digital | 10 µs trigger pulse; echo width % 58 = cm | Blocking read up to = 25 ms. The P variant is the 3.3 V part |
| MG90S Servo | PWM | 50 Hz, 1.0-2.0 ms pulse | Hardware LEDC channel, never <b>delay()</b> |
| IR clerance beam | Digital | Active low, interrupt on change | Interrupt, not pulled -- that is the reflex |

### On the 1 MHz SPI clock. Six readers spread across a 600 mm deck means runs of 400 mm or more on jumper wire. SPI reliability falls off with cable length long before the pin count becomes a problem, 1 MHz is still roughly a hundred times faster than the data demands. Lowering the clock is the cheapest mitigation; ribbon cable with interleaved ground is the next if it istn't enough.

### On the beam being an interrupt. Everything else here is polled in the main loop. The beam is the one input whose latency is part of a safety guarantee, so it gets an interrupt and the main loop never touches it. The protocol document is the right place to say so, because "interrupt, not polled" is a communication decision, not a wiring one. On the ESP32-S3 any GPIO can carry an interrupt, so this costs nothing -- on the Mega it would have spent one of only four interrupt capable pins.


# Link 3 -- Pi orchestrator <--> camera process

| Property | Value |
|---|---|
| Transport | Unix domain socket, <b>/run/parking/camera.sock</b> |
| Encoding | One JSON object per line |
| Processes | Orchestrator (control) and camera (OpenCV) run separately |

| Direction | Message | Meaning |
|---|---|---|
| Orchestrator -> camera | <b>{"cmd":"capture","session":"<uid>","seq":<n>}</b> | Capture and store an image against this session |
| Camera -> orchestrator | <b>{"ok":true,"seq":<n>,"path":"<file>"}</b> | Stored |
| Camera -> orchestrator | <b>{"ok":false,"seq":<n>,"err":"<code>"}</b> | Capture failed. Clears <b>IMAGE_AVAILABLE</b>; the record is flagged <b>IMAGE_UNKNOWN</b> |

### The orchestrator never waits on a reply. Capture is fire-and-forget: the barrier does not depend on it, and a camera that blocks must not be able to hold a cat at the gate. Thatis the whole reason this is a separate process on a socket rather then a function call -- a stalled capture stalls one process, not the control loop.