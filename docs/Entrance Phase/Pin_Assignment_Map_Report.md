# Pin Assignment Map -- Entrance Phase

## Convention 

### Throughout this document, Pi means the Raspberry Pi Model B+, and Controller means the ESP32-S3 on an ESP32-S3-DevKitC-1 (N8 or N16 -- quad flash, no PSRAM).

### Pin numbers are GPIO numbers, which on this board are also what is printed on the silkscreen. There is no separate Arduino-style numbering and no separate analog header. the ADC inputs are ordinary GPIOs.

### A pin is listed once. A bus shared by several phases is allocated in the shared section; a phase lists only the lines that belong to it alone.

### Check every assignment below against the silkscreen on your own board before wiring. The DevKitC-1 exists in more than one revision and they are not identical -- see Trap 3.

# Not Allocatable

## These are taken by the chip, the module or thw board. Nothing in any phase may use them

| GPIO | Taken by | Why it's fixed |
|---|---|---|
| 26-32 | SPIO/1 -- module flash | Espressif: usually used for SPI flash and PSRAM, not recommended for other use. On WROOM-1 modules they are not broken out at all |
| 35,36,37 | Module flash/PSRAM | Used for internal flash/PSRAM communication on WROOM-1 with Octal flash/PSRAM and on WROOM-2. Free on a quad-flash N8/N16, but treated as off-limits here -- the cost of being wrong is a board that boots unpredictably |
| 33,34 | Octal PSRAM | Free on N8/N16. Reserved here for the same reason as above |
| 19,20 | Native USB D- /D+ | This is the Link 1 transport. Using them as GPIO breaks the protocol link |
| 43,44 | UARTO TX/RX | The bridge port. Kept free so the boot log stays readable while the protocol link is in use |
| 0,3,45,46 | Strapping pins | Sampled at power-up. GPIO 0 + 46 select boot mode, GPIO 45 sets VDD_SPI voltage. See Trap 2 |
| 38 or 48 | Onboard RGB LED | Which one depends on board revision. See Trap 3 |

### This leaves roughly two dozen usable GPIOs, not fifty-four. That matters, and it is the single biggest difference from the Mega -- see the budget note at the end.

# Shared Buses -

### Allocated once, used by every phase.

| GPIO | Dir | Bus | Signal | Logic | Notes |
|---|---|---|---|---|---|
| 11 | OUT | SPI | MOSI | 3.3 V | All six RC522 readers |
| 12 | OUT | SPI | SCK | 3.3 V | Not the HX711's SCK -- see Trap 1 |
| 13 | IN | SPI | MISO | 3.3 V | --- |
| 14 | OUT | SPI | RST | 3.3 V | One reset line shared by all six readers |
| 8 | BIDIR | I<sub>2</sub>C | SDA | 3.3 V at the controller | Through a BSS138 converter -- see Trap 4 |
| 9 | OUT | I<sub>2</sub>C | SCL | 3.3 V at the controller | Through a BSS138 converter |

### SPI runs at 1 MHz rather than 4 MHz because of cable length across the deck; the reasoning is in the communication protocol report.

# Entrance Phase Allocation

| GPIO | Dir | Device | Signal | Logic | Notes
|---|---|---|---|---|
| 10 | OUT | RC522 (entrance) | CS | 3.3 V | No level shift -- the RC522 is 3.3 V native |
| 4 | IN | HX711 | DT | 3.3 V | --- |
| 5 | OUT | HX711 | SCK | 3.3 V | Bit-banged. Not SPI. See Trap 1 |
| 6 | OUT | HC-SR04P -- stop window | TRIG | 3.3 V |  10 µs pulse |
| 7 | IN | HC-SR04P -- stop window | ECHO | 3.3 V | <b>pulseIn</b>, 30 ms timeout. The P variant is the 3.3 V part |
| 15 | IN | IR clearance beam | Signal | 3.3 V | Active low, interrupt on change |
| 16 | OUT | Barrier servo (MG90S) | PWM | 3.3 V | LEDC hardware channel, 50 Hz, 1.0-2.0 ms. See Trap 5 |
| 17 | OUT | Lane signal LED | Red | 3.3 V | 150 Ω series resistor at 3.3 V |
| 18 | OUT | Lane signal LED | Green | 3.3 V | 150 Ω series resistor |
| 21 | OUT | Driver status LED | Red | 3.3 V | 150 Ω series resistor |
| 47 | OUT | Driver status LED | Yellow | 3.3 V | 150 Ω series resistor |
| 42 | OUT | Driver status LED | Green | 3.3 V | 150 Ω series resistor |

### Twelve pins. The camera is not listed: it is wired to the Pi, not the controller, and reaches the orchestrator over Link 3.

### Two LED units, not one. The lane signal LEDis red for the whole of a session and green when the lane is idle. The driver status LED signals the driver's own state at the stop window and barrier. They are opposite in IDLE, which is why they cannot share pins.


# Interrupts -

### Any GPIO on the ESP32-S3 can carry an interrupt. There is no interrupt bedget and no allocation table, because there is nothing to ration.

### One interrupt is used in this phase: GPIO 15, the clearance beam. Everything else is polled in the main loop. The beam is the one input whose latency is part of a safety guarantee -- it drives the barrier interlock -- so it gets an interrupt and the main loop never touches it.

### This is the clearest single gain from the board change. On the Mega this pin would have had to come from the six <b>attachInterrupt()</b> pins (2,3,18,19,20,21), two of which that build spent on I<sub>2</sub>C.


# Five Traps - 

## 1. Two different signals called SCK

### GPIO 12 is the SPI clock for the readers. GPIO 5 is the HX711's clock. They are unrelated and must never be joined. Label both wires at both ends.

## 2. The strapping pins are sampled at power-up

### GPIO 0, 3, 45 and 46 are read as the chip comes out of reset. A device that holds one of them at the wrong level at power-up changes the boot mode or the flash voltage, and the symptom is a board that sometimes does not start -- not a board that fails. Ther are listed as not allocatable for that reason. GPIO 3 also has a low-level glitch of about 60 µs at power-up, so it is unsafe even for an output.

# 3. The board has more than one revision  

### The addressable RGB LED is on GPIO 38 on v1.1 and GPIO 48 on the initial v1.0. Both are reserved above so the map works on either, but if you want one of them back, check which board you have first. This is also why every assignment in this document needs checking against your own silkscreen.

# 4. The level shifter moved

### On the Mega, the RC522 was the part that needed shifting. On the ESP32-S3 it does not: the reader is 3.3 V native and so is the controller, so that whole problem disappears.

### It reappears on the LCD. The PCF8574 backpack runs at 5 V and puts 5 V on SDA and SCL, which the controller is not tolerant of. A BSS138 4-channel bidirectional converter sits on both I<sub>2</sub>C lines, controller side at 3.3 V, backpack side at 5 V. Do not substitute series resistor -- on an open-drain bus with pull-ups on the far side, they change the bus timing rather than the voltage.

# The servo signal is marginal at 3.3 V

### The MG90S expects a 5 V logic pulse and is specified for one. It usually responds to 3.3 V, which is the kind of "usually" that works on the bench and fails on the day. If the barrier is erratic, a single-channel shifter or a small MOSFET on the signal line is the fix, and the servo's power still comes from the 5 V rail either way, never from the controller.

<hr>

# Totals

|    | Count |
|---|---|
| Not allocatable | 19 GPIOs (26-37, 19, 20, 43, 44, 0, 3, 45, 46, and 38 or 48) |
| Shared buses | 6 |
| Entrance phase | 12 |
| Interrupt used by this phase | 1 -- GPIO 15, the clearance beam |

### Remaining free for the parking and exit phases: GPIO 1, 2, 39, 40, 41, and whichever of 38/48 your revision leaves unused.

### that is the number to take seriously. The parking phase needs four more chip selects plus the camera rail's stepper and endstop; the exit phase needs a chip select, a servo, a beam and its LEDs. Five or six free pins do not cover that.

### The constraint swapped when the board changed. On the Mega, pins were plentiful and interrupt were scarce. On the ESP32-S3, interrupts are free and pins are scarce. Releasing GPIO 33-37 is possible on a quad-flash N8/N16 and buys five back, but it is a decision to make deliberately and verify on the bench, not a default.

### The clean answer is one controller per phase, which makes this table a per-board allocation rather than a system-wide one and removes the problem instead of squeezing it.

<hr>

# Sources -

- [ESP32-S3-DevKitC-1 v1.1 user guide](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32s3/esp32-s3-devkitc-1/user_guide_v1.1.html)
- [ESP-IDF GPIO & RTC GPIO -- ESP32-S3](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/peripherals/gpio.html)
- [ESP32-S3 Schematic Checklist - strapping pins](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/schematic-checklist.html)