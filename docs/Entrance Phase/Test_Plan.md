# Test Plan -- Entrance Phase 

## Purpose

### This document is written before anything is built. Every test below states the question it answers, the pass condition as a number, and -- the part that matters -- what changes in the design if it fails.

### A test whose failure changes nothing is not worth running, Each entry here either confirms a design decision or forces a named alternative, and the alternative is written down now, while is still a design choice rather than a rescue.

### Four numbers in the finished documents are currently unknown and are filled in from here: the weight window, T<sub>settle</sub>, the stop-window zone boundaries, and the maximum RFID read depth.

<hr>

# Order

### Before the deck is cut -- these decide what gets built, so running them late means rebuilding.

| # | Test |
|---|---|
| T1 | Ultrasonic stop-window resolution |
| T2 | RFID read depth through plywood |
| T3 | Tag on a die-cast car |

### After the deck, before the wiring is final

| # | Test |
|---|---|
| T4 | Load cell peak capture on a rolling pass |
| T5 | Weight window calibration |
| T6 | Servo settling time |

### After wiring 

| # | Test |
|---|---|
| T7 | Serial round trip under load |
| T8 | SPI reliability at 1 MHz over 400 mm |
| T9 | I<sub>2</sub>C through the level converter |
| T10 | Fault injection |

<hr>

# T1 -- Ultrasonic stop-window resolution

### The highest-related risk in the build. Everything downstream of positioning depends on it.

### <b>Question</b>. Can an HC-SR04P distinguish a car inside a stop window a few centimetres wide from one outside it, in a lane that has walls?

### The doubt is specific: the sensor has roughly a 15<sub>o</sub> beam and a ~2 cm minimum range. At model scale the lane walls may return an echo before the car does, and a car stopped very close may return nothing at all.

### <b>Method</b>. Mount the sensor at its intended height and angle. Place a car at 2 cm intervals from 1 cm to 30 cm. Twenty readings at each position. Record the mean and the standard deviation. Run the whole sweep twice -- once with the lane walls in place, once without.

### <b>Pass</b>. At the two window boundaries, the means differ by more than four standard deviations, so a single reading places the car on the correct side without averaging. And the walls-in-place sweep matches the walls-removed sweep within one standard deviation.

### <b>Fail</b> -> the design changes. Replace the distance sensor with a second IR break-beam at the stop line, the same part as the clearance sensor. Consequences, all known in advance:

###     -> E4 and E5 collapse into a single break/clear pair, like E11 and E12
###     -> POSITIONING loses its 5-attempt retry loop -- a beam either breaks or it does not, so the reposition counter has nothing to count
###     -> The <b>DIST</b> message leaves the protocol; <b>BEAM</b> gains a second instance
###     -> The watchdog loses its sensor andmust be rebuilt on the pad, or dropped
###     -> One more GPIO, which the pin budget can take

### Also record. What the sensor reads with the car at 1 cm. If it reads a large value rather then failing, that is a false "lane empty" and the fault report's frozen-reading test is not enough -- it needs a minimum-plausible-distance check as well.

# T2 -- RFID read depth through plywood

### <b>Question</b>. Does an RC522 read a tag through 12 mm plywood plus the car's ground clearance?

### <b>Method</b>. Reader flat under a 12 mm plywood offcut. Tag on the car's underside. Raise the car in 2 mm steps from contact to 20 mm. Twenty read attempts at each height. Record the read rate, not just pass/fail.

### <b>Pass</b>. 20 out of 20 at the real gound clearance, with 4 mm of margin above it.

### Anything less than 20/20 is a fail, and the reason is worth stating: <b>an intermittent reader is worse than no reader</b>. The state machine treats a failed read as <b>REJECTED_TAG</b> and turns the vehicle away. a reader that works 90% of the time rejects one legitimate car in ten, and that presents as a mysterious, unreproducible bug rather than as a broken part.

### <b>Fail -> the design changes</b>, in this order of preference:

###     1. Route a 6 mm pocket in the underside of the deck above each reader, leaving 6 mm of material rather than 12
###     2. Move the tag to the car's side and the reader into the lane wall -- shorter path, but the reader is then visible
###     3. Move to 125 kHz, which penetrates better but carries much less data and needs different tags

# T3 -- Tag on a die-cast car

### <b>Question</b>. The model cars are metal. 13.56 MHz does not pass metal, so what makes a tag readable on one?

### <b>Method</b>. Three conditions, twenty attempts each, at the clearance that passes T2: plain tag flat on the metal underside; plain tag on a 3 mm plastic spacer; on-metal (ferrite-backed) tag flat on the metal.

### <b>Pass</b>. One of the three reaches 20/20. Record which, and the spacer thickness if that is the answer.

### <b>Fail</b> -> on-metal tags for every car, which is a cost and a lead time, not a design change. Worth knowing before the cars are prepared rather than after.

# T4 -- Load cell peak capture on a rolling pass

### <b>Question</b>. At 80 SPS, does the running peak capture the true gross weight of a car rolling across the pad?

### <b>Method</b>. Weight each car statically, centred on the plate. Then roll it across at three speeds -- slow, natural, fast -- ten passes each. Compare the captured peak against the static weight.

### <b>Pass</b>. The peak is within 5% of static at all three speeds.

### <b>Fail -> diagnose before changing anything</b>. The two causes needs opposite fixes:

###     -> Slow passes read correctly, fast ones read low -> <b>sample rate</b>. 80 SPS is already the HX711 maximum, so the fix is geometry: lengthen the pad so the car spends longer fully on it
###     -> All passes read low, including slow ones -> <b>geometry</b>. The pad is shorter than the wheelbase, so the car is never fully supported. Lengthen the plate.
###     -> Readings vary wildly pass to pass -> <b>mounting</b>. The cell cantilevered, or something soft is under the plate

# T5 -- Weight window calibration

### <b>Question</b>. What are W<sub>min</sub> and W<sub>max</sub> at bench scale? The documents carry 800-3500 kg, which is the real-vehicle range and meaningless for model cars.

### <b>Method</b>. Weigh every model car staically on the plate. Then weigh three things that are not cars but could land on the pad: a hand resting on it, a phone, a book.

### <b>Pass</b>. The car range and the not-a-car range do not overlap. Set W<sub>min</sub> and W<sub>max</sub> to the car range widened by 20% at each end, and confirm the three non-car objects still fall outside.

### <b>Fail</b> -> the pad cannot classify, and the weight gate is doing no work. Then either the heaviest non-car object has to be excluded some other way, or the gate becomes a presence detector only and the documents must stop claiming it classifies.

### This is the test the whole system is blocked on. Until it runs, one of the entrance phase's two gates has no number.

# T6 -- Servo settling time

### <b>Question</b>. What is T<sub>settle</b>?

### This is the only way that value is ever obtained, because the servo has no position feedback -- the fault report lists it as undetectable, and an undetectable motion can still be measured once, by eye, outside the system.

### <b>Method</b>. Command close from fully open. Record at 60 fps with a phone. Count frames from command to the arm coming to rest, including bounce. Ten repetitions. 

### <b>Pass</b>. A consistent number. Set T<sub>settle</sub> to the worst of the ten plus 50%.

### <b>Fail</b> ->if the ten vary by more than 2:1, the servo is being starved. Check that it is on the 5 V rail and not the controller, then repeat.

# T7 -- Serial round trip under load

### <b>Question</b>. Is the protocol report's "10 ms typical, 50 ms worst case" true? Right now it is an estimate presented in a table that looks measured.

### <b>Method</b>. The Pi sends <b>PING</b> with a timestamp and records the interval tothe <b>ACK</b>. Ten thousand round trips, while the camera process is running and the Pi is under load -- an idle Pi is not the condition the number is claimed for.

### <b>Pass</b> Median <= 15 ms and 99.9th percentile <= 50 ms.

### <b>Fail</b> -> the design does not collapse, it extends. a worse tail strengthens the argument that reflexes belong on the controller; it does not weaken it. If the 99.9th percentile is far above 50 ms, more logic moves down: the obvious next candidate is the position check, which currently costs a round trip per reading.

### Record the full distribution, not just the two numbers. Replace the estimates in the protocol report's timing table with the measured values and say they were measured.

# T8 -- SPI reliability at 1 MHz over 400 mm

### <b>Question</b>. Does the clock reduction from 4 MHz to 1 MHz actually buy reliable reads over the longest cable run on the deck?

### <b>Method</b>. Ten thousand <b>VersionReg</b> reads from the furthest reader, with all six connected and the servo running.

### <b>Pass</b>. Ten thousand correct values. <b>0x00</b> or <b>0xFF</b> is a failure, not noise -- those are the values the fault report uses to declare the reader dead, so an unreliable bus produces spurious hard faults.

### <b>Fault</b> -> 500 kHz, then ribbbon cable with interleaved ground, in that order. Both are already named in the protocol report as the planned mitigations.

# T9 -- I<sub>2</sub>C through the level converter

### <b>Question</b>. Does the BSS138 hold up at 100 kHz with the PCF8574's pull-ups on the 5 V side?

### <b>Method</b>. One thousand LCD writes. Count NACKs.

### <b>Pass</b>. Zero NACKs.

### <b>Fail</b> -> drop to 50 kHz. A level converter on an open-drain bus slows edges, the LCD has no latency requirement worth defending.

# T10 -- Fault injection

### <b>Question</b>. Does the fault report describe what the system actually does?

### A fault report written and never exercised is a guess. This is the test that converts it into a claim.

### <b>Method</b>. Induce each fault, confirm the expected code arrives on Link 1 within the stated window, and confirm the lane is withdrawn.

| Induce | Expect | Within |
|---|---|---|
| Disconnect HX711 DOUT | <b>FAULT,HX711,NORESP</b> | 200 ms |
| Short the load cell bridge | <b>FAULT,HX711,RAIL</b> | 200 ms |
| Foul the plate, then tare | <b>FAULT,HX&!!,TARE</b> | after 3 attempts |
| Disconnect RC522 MISO | <b>FAULT,RC522,NOVER</b> | at next self-test |
| Cover the ultrasonic face | <b>FAULT,USOUND,NOECHO</b> | 5 poll periods |
| Block the beam with the lane empty | <b>FAULT,BEAM,STUCKBRK</b> | immediate |
| Disconnect the LCD SDA line | <b>FAULT,LCD,NOACK</b> | at next write |
| Unplug the USB cable | Link loss behaviour, barrier does not move | 1 s |

### <b>Pass</b>. Every row produces its code, and the barrier nehaves as the fault report says -- closed for every hard fault except the two <b>BEAM</b> codes, which hold it open.

### The last row is the one to run twice, once with the barrier open and once with it closed. A barrier that closes on link loss is the failure this whole design is built to prevent, and it is the only test here where result is dangerous rather than merely incorrect.

### <b>Fail</b> -> the faultreport is wrong, not the system. Correct the document from the observed behaviour.

<hr>

# What Is Not Tested, And Why

| Not tested | Why |
|---|---|
| Barrier reached position | No feedback exist. T6 measures the time; nothing measures arrival. A limit switch would make it testable. |
| LED failure | An LED failed open is indistinguishable from an LED commanded off without current sensing. |
| Power loss | No voltage-sense line on the backup battery. The behaviour on restore can be tested; the detection cannot, because there is none. |

### All three are listed as undetectable in the fault report. They are listed again here because a test plan that quietly omits them would imply coverage the build does not have.

<hr>

# Recording 

### One file per test, committed beside the documents: the raw readings, the computed pass condition, the data, and a one-line verdict.

### Raw numbers, not concluions. "T1 passed" os worth nothing in six months. The sweep that shows the standard deviation at each position is worth something, and it is what makes the stop-window boundaries in the state machine defensible rather than chosen.