# BlackMamba Training Island — ROADMAP

## From bench prototype to regenerative digital gym

This roadmap turns the BMTI concept into a staged engineering program. Each phase has a clear technical goal and a gate that must be passed before increasing complexity.

---

# Phase 0 — Physics Lab

## Goal

Validate the mechanical and electrical model before selecting power hardware.

## Work

- [ ] define target maximum cable force
- [ ] define maximum cable velocity
- [ ] define maximum travel
- [ ] select initial drum radius
- [ ] model motor torque and RPM
- [ ] model transmission options
- [ ] model cable tension and safety factor
- [ ] estimate thermal load
- [ ] estimate regenerative efficiency
- [ ] define safe operating envelope
- [ ] build numerical simulator

## Core equations

```text
F = torque / radius
P = F * velocity
E = integral(P dt)
```

## Deliverables

```text
simulator/
  force_model.py
  motor_model.py
  drum_model.py
  energy_model.py

docs/
  safety_limits.yaml
```

## Gate

We can answer:

> What motor, drum, transmission and cable are required to deliver X force at Y speed within safe thermal limits?

---

# Phase 1 — Motor Bench

## Goal

Control a real motor as a programmable resistance source.

## Hardware

- [ ] PMSM / BLDC servo
- [ ] regenerative-capable servo drive
- [ ] encoder
- [ ] DC power source
- [ ] braking resistor for early tests
- [ ] torque or load sensor
- [ ] drum
- [ ] cable
- [ ] rigid test frame
- [ ] hardware E-STOP

## Software

- [ ] read encoder
- [ ] read force / torque
- [ ] read current
- [ ] command torque
- [ ] log synchronized telemetry
- [ ] watchdog
- [ ] current limit
- [ ] velocity limit
- [ ] travel limit

## Test method

No human loading initially.

Use:

- calibrated masses
- springs
- dynamometer
- external actuator

## Gate

The system produces repeatable target cable force within the chosen tolerance.

---

# Phase 2 — Digital Weight

## Goal

Make the first virtual resistance profiles feel physically distinct and predictable.

## Modes

- [ ] constant force
- [ ] elastic
- [ ] progressive
- [ ] eccentric overload

Example:

```text
Concentric = 25 kg equivalent
Eccentric  = 32 kg equivalent
```

## UI

Display at minimum:

```text
FORCE
POSITION
VELOCITY
POWER
ENERGY
MACHINE STATE
```

## Gate

Repeated trials reproduce the programmed force curve and a test user can clearly distinguish each mode.

---

# Phase 3 — Safety Prototype

## Goal

Build the independent safety architecture before increasing available force.

## Hardware

- [ ] safety MCU
- [ ] STO path where supported
- [ ] contactor
- [ ] fail-safe brake
- [ ] mechanical release / clutch concept
- [ ] E-STOP
- [ ] limit switches
- [ ] independent watchdog

## Required machine states

```text
BOOT
SELF_TEST
SAFE_IDLE
ARMED
ACTIVE
ASSIST
STOPPING
FAULT
EMERGENCY
LOCKOUT
```

## Fault injection tests

- [ ] remove encoder signal
- [ ] remove force sensor signal
- [ ] exceed current
- [ ] exceed velocity
- [ ] exceed travel
- [ ] break controller communication
- [ ] crash application computer
- [ ] crash real-time controller
- [ ] activate E-STOP
- [ ] remove mains power

## Gate

No single tested fault can cause uncontrolled dangerous cable traction.

---

# Phase 4 — BMTI Tower Alpha

## Goal

Build the first human-usable single-channel training tower.

## Hardware

```text
Vertical Column
      |
Adjustable Pulley
      |
    Cable
      |
     Drum
      |
    Servo
      |
 Servo Drive
      |
    DC Bus
```

## Features

- [ ] adjustable pulley height
- [ ] interchangeable handles
- [ ] ROM calibration
- [ ] load calibration
- [ ] exercise presets
- [ ] session logging

## Force modes

- [ ] constant
- [ ] elastic
- [ ] eccentric
- [ ] isokinetic
- [ ] spotter

## Initial exercises

- [ ] curl
- [ ] triceps extension
- [ ] row
- [ ] pulldown
- [ ] squat
- [ ] deadlift
- [ ] lateral raise

## Gate

One tower safely replaces multiple conventional cable-station behaviors.

---

# Phase 5 — Force Platform

## Goal

Add ground-reaction and balance sensing.

## Hardware

- [ ] four or more load cells
- [ ] synchronized ADC
- [ ] calibration fixture

## Compute

- [ ] total vertical force
- [ ] center of pressure
- [ ] left/right distribution
- [ ] stability
- [ ] weight shift

## Gate

The system can detect repeatable compensation patterns during exercise.

---

# Phase 6 — Dual Motor Alpha

## Goal

Add independent left and right force channels.

```text
LEFT                  RIGHT
Motor L               Motor R
   |                      |
Cable L               Cable R
```

## Capabilities

- [ ] independent force commands
- [ ] synchronized bilateral mode
- [ ] unilateral mode
- [ ] asymmetry detection
- [ ] automatic balancing mode
- [ ] mirror mode

## Metric

```text
DeltaF = F_left - F_right
```

## Gate

Each side is independently measurable and controllable while remaining synchronized when requested.

---

# Phase 7 — Regeneration

## Goal

Recover measurable user-generated mechanical energy.

## Architecture

```text
Motor / Generator
       |
   Servo Drive
       |
     DC Bus
       |
 Supercapacitor
       |
    Battery
```

## Measure

- [ ] mechanical input
- [ ] electrical recovery
- [ ] conversion losses
- [ ] thermal losses
- [ ] instantaneous efficiency
- [ ] session efficiency

## Gate

Real exercise produces repeatable, measured electrical recovery without compromising force control.

---

# Phase 8 — Geometry Engine

## Goal

Move from a tower to a programmable training island.

## Add

- [ ] motorized vertical pulley carriages
- [ ] upper anchors
- [ ] lower anchors
- [ ] articulated side arms
- [ ] column rotation or equivalent geometry system

Each anchor has:

```text
x
y
z
orientation
cable_direction
```

## Gate

A wide set of movement patterns can be configured without major manual reassembly.

---

# Phase 9 — Exercise Engine

## Goal

Make exercises data, not firmware.

Example:

```yaml
exercise:
  id: bulgarian_split_squat
  name: Bulgarian Split Squat

geometry:
  anchor: low
  bilateral: true

load:
  mode: eccentric
  concentric_kg: 60
  eccentric_multiplier: 1.30

target:
  reps: 10

safety:
  spotter: true
```

## Initial library

- [ ] squat
- [ ] deadlift
- [ ] bench / cable press
- [ ] shoulder press
- [ ] row
- [ ] pulldown
- [ ] curl
- [ ] triceps extension
- [ ] lateral raise
- [ ] fly
- [ ] hip thrust
- [ ] lunge
- [ ] Bulgarian split squat
- [ ] core rotation

## Gate

A new exercise can be introduced without modifying safety firmware.

---

# Phase 10 — Athlete Profile

## Goal

Make the machine remember the user and restore safe personalized configuration.

## Store

- [ ] strength history
- [ ] ROM
- [ ] velocity profile
- [ ] power profile
- [ ] asymmetry history
- [ ] exercise presets
- [ ] personal records
- [ ] calibration data

## Flow

```text
USER IDENTIFIED
      |
PROFILE LOADED
      |
GEOMETRY RESTORED
      |
LOAD PROFILE RESTORED
      |
SESSION READY
```

## Gate

A returning user can safely resume training with minimal manual configuration.

---

# Phase 11 — Adaptive Training

## Goal

Modify load inside a set based on measured performance.

## Inputs

- [ ] velocity loss
- [ ] power loss
- [ ] ROM degradation
- [ ] asymmetry
- [ ] repetition timing
- [ ] user force

Example:

```text
Rep 1  0.72 m/s
Rep 2  0.70
Rep 3  0.67
Rep 4  0.60
Rep 5  0.51
Rep 6  0.42
```

The supervisory layer may reduce resistance or enable assistance while remaining bounded by the safety controller.

## Gate

Adaptive behavior is stable, explainable, bounded and repeatable.

---

# Phase 12 — Vision

## Goal

Add body geometry as an additional measurement source.

## Add

- [ ] camera
- [ ] depth sensor if justified
- [ ] pose estimation
- [ ] joint tracking

## Track

- [ ] knees
- [ ] hips
- [ ] shoulders
- [ ] elbows
- [ ] trunk

Vision provides observations only. It never bypasses deterministic safety or low-level force control.

## Gate

The system can correlate measured force with body motion reliably enough to improve setup or analysis.

---

# Phase 13 — BMTI Beta

## Goal

Integrate the first complete island.

## Includes

- [ ] two independent force channels
- [ ] variable geometry
- [ ] force platform
- [ ] regeneration
- [ ] athlete profiles
- [ ] exercise engine
- [ ] adaptive resistance
- [ ] complete UI
- [ ] independent safety controller

## Validation

- [ ] endurance cycle testing
- [ ] thermal soak testing
- [ ] repeated emergency-stop testing
- [ ] sensor fault testing
- [ ] mechanical wear inspection
- [ ] cable inspection schedule
- [ ] calibration drift testing

## Gate

The integrated island survives extensive automated and supervised testing without losing deterministic safety behavior.

---

# Phase 14 — Gym Microgrid

## Goal

Share regenerated energy between multiple training islands.

```text
BMTI A --\
BMTI B ---\
BMTI C ----+---- DC BUS
BMTI D ---/
BMTI E --/
```

## Energy policy

```text
Direct station-to-station use
        |
Charge supercapacitor
        |
Charge battery
        |
Grid / dump load as required
```

## Gate

Multiple stations exchange energy without interfering with force control or safety isolation.

---

# Phase 15 — Digital Gym

## Goal

Operate the full facility as one monitored system.

## Dashboard

```text
STATIONS ONLINE
ACTIVE USERS
POWER GENERATED
POWER CONSUMED
ENERGY RECOVERED
SYSTEM HEALTH
MAINTENANCE STATE
```

## Capabilities

- [ ] maintenance telemetry
- [ ] machine health
- [ ] session analytics
- [ ] exercise deployment
- [ ] reservations
- [ ] coach dashboard
- [ ] fleet configuration

---

# Phase 16 — Ecosystem

## Hardware families

```text
BMTI One
BMTI Dual
BMTI Rehab
BMTI Pro
```

## Software

```text
BMTI OS
Force Engine
Exercise Library
Athlete Profiles
Coach Dashboard
Fleet Manager
```

## API

Third-party resistance profiles may be supported only through a constrained interface enforced by the Safety Engine.

Conceptually:

```text
requested_force = profile(machine_state)
final_force = safety_engine(requested_force)
```

External software never receives direct unrestricted motor authority.

---

# Recommended Build Order

```text
01 Physics simulation
        |
02 Motor bench
        |
03 Force control
        |
04 Independent safety
        |
05 Single tower
        |
06 Force platform
        |
07 Dual motors
        |
08 Regeneration
        |
09 Variable geometry
        |
10 Exercise engine
        |
11 Adaptive training
        |
12 Vision
        |
13 Full island
        |
14 Gym microgrid
```

---

# First Major Milestone — BMTI-MVP

The first compelling demonstration should be simple and undeniable.

A user sees one cable with no traditional weight stack.

We select:

```text
20 kg equivalent
```

Then:

```text
40 kg equivalent
```

Then activate:

```text
ELASTIC
```

Resistance increases through the movement.

Then:

```text
ECCENTRIC +30%
```

The return phase becomes heavier.

Then:

```text
SPOTTER
```

The system detects failure and safely reduces required user force.

After the set, the UI displays:

```text
Force curve
Power curve
ROM
Peak force
Velocity loss
Energy recovered
```

At that point the project no longer needs to explain the core idea.

**The idea is physically demonstrated.**

---

# North Star

The final product should allow a user to enter one compact station and request an objective rather than a machine:

> Train legs, back and chest.

The system configures:

- geometry
- resistance
- range of motion
- force curve
- left/right behavior
- safety limits
- adaptive assistance
- telemetry
- regenerative behavior

The gym becomes a programmable biomechanical platform rather than a room full of fixed mechanisms.
