<p align="center">
    <img src="docs/logo.png" alt="Parking Orchestrator" width="640">
</p>

## A four-bay automated car park, designed as a working bench model.

<hr>

## What this is

#### A physical, single-level car park with four bays, built at model scale and driven by real embedded software. A vehicle is weighed as it rolls in, identified by its tag, assigned a bay, and tracked until it leaves.

#### It is built in three phases -- entrance, parking, exit -- and each phase is fully specified before any of ot is wired. This repository is the specification. The build follows it, not the other way round.

#### The point of the project is not the car park. It is the discipline: one owner per component, one owner per piece of data, every state machine event traceable to a protocol message, and every timeout justified by a number rather than a guess.

## Architecture

#### Two boards witha strict division of responsibility.

| --- | Raspberry Pi 3 Model B+ | ESP32-S3 |
|---|---|
| Owns | Decisions, the database, computer vision | Every GPIO |
| Language | Python | C++ |
| Holds | Bay state, session records, the lane event log | No state that outlives a frame, except two reflexes |

#### The rule that produced this split: decision live where the data lives, reflexes live where the latency is.

#### Anything that depends on bay state or the vehicle database is decided on the Pi, because only the Pi holds them. Anything that must react in milliseconds stays on the controller, even when the Pi owns the intent behind it -- the serial round trip is ~10 ms typical and 50 ms worst case, and a barrier that waits for a rounds trip before stopping is a barrier that closes on a car.

#### Exactly two reflexes live on the controller: the barrier interlock, and the clearance beam that feeds it.

# Status

#### Honest, because a reader finds out in thirty seconds anyway.

| Phase | Design | Firmware | Built |
|---|---|---|---|
| Entrance | Complete -- seven documents | Not started | Not started |
| Parking | In Process | --- |--- |
| Exit | In Process | --- | --- |

#### Nothing here has been measured on hardware yet. the test plan exists precisely because of that: it states what will be measured, the pass condition as a number, and what changes in the design if a test fails. Two of its tests must run before the deck is cut, because their failure paths changes what gets built.

# Documents

| Document | What it settles |
| Flowchart | The entrance sequence, end to end. 54 nodes, validated: every decision has exactly two labelled exits,every loop has a door |
| Component Ownership | Which board each component is wired to, which board decides what it does, and who owns each piece of data | 
| State Machine | Ten states, eighteen events, twenty-five transistions, eight invariants |
| Communication Protocol | The frame format, the message catalogue, and the map from every message to the evnt it produces |
| Pin Assignment Map | GPIO allocation, what the chip reserves, and five traps worth knowing before wiring |
| Fault Report | How each fault is detected, the startup self-test, and the faults that cannot be detected at all |
| Test Plan | Ten test, each with a pass number and the design change its failure forces |

# Design decision worth reading

### Rather than making a reviewer hunt, the reasoning that took the longest:

####        -> Why <b>REFUSED</b> carries a reason but <b>REFUSED_FULL</b> is its own state. If two situation leave by the same exits they are one state with a reason field; if they leave by different exits they are different states. One of these refusals self-heals when a bay frees and one cannot resolve without a person.
####        -> Why there is no <b>DEGRADED</b> state. a camera fault changes how thoroughly the gate records, not what it is doing. Modelling it as a state would need a degraded twin of every state. It is a mode flag.
####        -> Why there is no <b>WEIGHT_AVAILABLE</b> flag, though there is an <b>IMAGE_AVAILABLE</b> one. The camera is an enrichment; the weight is the gate that separates a vehicle from an object, and it runs before identity exists. A gate with no weight reading cannot tell a car from a trolley.
####        -> Why repeated zeros from the ultrasonic are a fault and not an empty lane. The lane has a far wall at a known distance, so a working sensor always returns something. Geometry resolves what the reading alone cannot.
####        -> Why the barrier is never auto-closed on link loss. a closed barrier with no controller is an inconvenience. A barrier that closes on a car that may be underneath it is damage.
