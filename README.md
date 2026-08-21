# BlackMamba Training Island

## Regenerative Intelligent Training Platform

**BlackMamba Training Island (BMTI)** is a software-defined, regenerative training platform that replaces fixed weight stacks with programmable electromechanical resistance.

The system combines bidirectional servo motors, force sensing, variable geometry, regenerative energy recovery, independent left/right channels, biomechanics telemetry, and a safety-first control architecture.

> The hardware produces force. The software decides how that force should feel.

---

## Vision

Build a compact universal training island capable of replacing multiple conventional gym machines through:

- programmable digital resistance
- variable force curves
- eccentric overload
- isokinetic and isometric modes
- adaptive spotter assistance
- independent bilateral loading
- force-platform biomechanics
- regenerative braking and local energy reuse
- user profiles and session telemetry
- mechanically neutral fail-safe behavior

The long-term goal is to turn the gym from a collection of fixed-purpose machines into a **programmable physical space of forces**.

---

## Core Principle

Traditional machine:

```text
WEIGHT -> CABLE -> USER
```

BMTI:

```text
SOFTWARE
   |
CONTROL
   |
MOTOR / GENERATOR
   |
TRANSMISSION
   |
CABLE
   |
USER
```

The training load becomes a function rather than a fixed mass:

```text
F = f(position, velocity, acceleration, time, geometry, user_force, mode)
```

This enables resistance to change continuously throughout a repetition.

---

## System Architecture

```text
                         USER
                           |
                    Handle / Bar
                           |
                     Training Cable
                           |
                  Adjustable Pulley
                           |
                  Drum / Transmission
                           |
                  PMSM / BLDC Servo
                    Motor / Generator
                           |
                       Servo Drive
                           |
                         DC BUS
                  _________|_________
                 |         |         |
            Supercap    Battery    DC Supply
                 |
          Auxiliary Loads
```

---

## Dual-Channel Force System

The target architecture uses two independent force channels:

```text
LEFT CHANNEL                RIGHT CHANNEL

Motor L                     Motor R
   |                           |
Drum L                      Drum R
   |                           |
Cable L                     Cable R
   |                           |
User Left                   User Right
```

This allows:

- independent left/right loading
- unilateral training
- asymmetry measurement
- automatic balancing
- rehabilitation protocols
- mirror-mode training

The machine may command different forces on each side:

```text
F_left(t) != F_right(t)
```

---

## Motor and Force Model

Primary candidate:

- PMSM or BLDC servo
- absolute encoder
- Field Oriented Control (FOC)
- regenerative servo drive
- high torque at low speed
- fast current/torque loop
- thermal monitoring

Motor torque is approximately proportional to current:

```text
torque = Kt * current
```

For a drum radius `r`:

```text
force = torque / r
```

Example:

```text
Target cable force: 500 N
Drum radius:        0.05 m
Required torque:    25 Nm
```

That is roughly equivalent to 51 kgf of cable traction before transmission losses and safety derating.

---

## Mechanical Counterbalance

The counterweight is **not the primary training load**.

Its job is to compensate for:

- moving pulley assemblies
- linear carriages
- articulated arms
- accessories
- cable pretension
- static mechanism weight

The design target is a **neutral mechanical state**.

If electrical power is lost:

- no arm should collapse
- no cable should violently retract
- no suspended mass should fall uncontrolled
- the mechanism should remain inherently stable

---

## Programmable Resistance Modes

### Constant Load

Maintains approximately constant cable force through the range of motion.

```text
F(x) = constant
```

### Eccentric Overload

Different resistance depending on motion direction.

Example:

```text
Concentric: 25 kg equivalent
Eccentric:  32 kg equivalent
```

### Elastic / Virtual Band

Resistance grows with displacement.

```text
F = k * x
```

### Progressive Curve

```text
F(x) = F0 + kx
```

### Isokinetic

The controller increases resistance as needed to keep cable speed below a target.

### Isometric

The machine maintains a position while measuring user force.

### Explosive

Reduced resistance with emphasis on acceleration, velocity and power.

### Adaptive Spotter

If velocity, force or ROM deteriorate beyond configured limits, assistance increases gradually.

### Fatigue Adaptive

Resistance changes across the set according to measured performance.

### Mirror Mode

One limb can provide the motion/force reference for the opposite limb.

### Partner Mode

Resistance responds dynamically within safe bounded rules.

---

## Geometry Engine

The training stimulus depends on both cable force and cable direction.

Each anchor point is represented by position and orientation in space:

```text
anchor:
  x
  y
  z
  orientation
  cable_direction
```

The system separates high-power force generation from low-power geometry positioning.

### Power system

```text
Power Servo -> Transmission -> Cable -> User
```

### Geometry system

```text
Small Servo / Stepper -> Linear Guide -> Pulley Position
```

This keeps the machine lighter, simpler and more efficient.

---

## Force Platform

The base platform uses multiple load cells to estimate:

- body weight
- vertical force
- center of pressure
- left/right balance
- stability
- weight shift
- compensation patterns

```text
+------------------------+
| *                    * |
|                        |
|          USER          |
|                        |
| *                    * |
+------------------------+
```

Combined with cable force and cable position, the machine can estimate much more of the actual mechanics of each exercise.

---

## Regenerative Energy System

The motor is bidirectional:

```text
MOTOR <-> GENERATOR
```

During user-driven resisting phases:

```text
Human Mechanical Energy
          |
     Motor / Generator
          |
      Servo Drive
          |
        DC BUS
          |
     Supercapacitor
          |
        Battery
```

The objective is not to make unrealistic claims about human power generation. The goal is to recover energy that would otherwise become heat and reuse it locally.

Potential uses:

- display and UI
- sensors
- lighting
- control electronics
- local cooling
- subsequent assisted motion
- energy sharing between stations

---

## Gym Microgrid

Multiple BMTI stations can share a common DC energy bus.

```text
BMTI-01 --\
BMTI-02 ---\
BMTI-03 ----+---- DC BUS ---- Supercaps ---- Battery
BMTI-04 ---/        |
BMTI-05 --/         +---- Displays
                    +---- Lighting
                    +---- Cooling
                    +---- Auxiliary systems
```

A regenerating station can potentially provide energy directly to another station that is currently consuming it.

```text
User A -> Generator A -> DC Bus -> Motor B -> User B
```

---

## Sensors

Minimum sensor set:

- absolute motor encoder
- phase current
- motor torque estimate / torque sensor
- cable position
- cable speed
- cable acceleration
- cable tension
- motor temperature
- drive temperature
- force-platform load cells
- mechanical limit sensors
- user presence / occupancy

Future extensions:

- depth camera
- pose estimation
- IMUs
- heart-rate integration
- wearable integration
- EMG research interfaces

---

## Control Architecture

```text
Sensors
   |
State Estimator
   |
Exercise Engine
   |
Force Profile
   |
Safety Limiter
   |
Torque Controller
   |
Servo Drive
```

Control responsibilities are separated by time scale.

### Fast loop

- motor current
- motor torque

### Mid-level loop

- velocity
- position
- cable tension

### Supervisory layer

- exercise logic
- user profile
- fatigue estimation
- UI
- telemetry

---

## Safety Architecture

Safety must never depend on a single application computer.

Minimum layers:

1. normal servo control
2. independent torque limiter
3. hardware emergency-stop circuit
4. fail-safe brake
5. mechanical clutch or release
6. physical end stops
7. independent watchdog
8. supervisory software limits

The physical emergency stop must work independently of the OS, network and graphical interface.

Suggested machine states:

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

A fault may never transition directly back to ACTIVE.

```text
FAULT -> RESET -> SELF_TEST -> SAFE_IDLE
```

---

## Force Engine

The central software component is the **Force Engine**.

Inputs:

```text
position
velocity
acceleration
direction
user force
exercise
user profile
fatigue state
geometry
```

Output:

```text
requested cable force
```

Conceptually:

```text
F_cmd = F_base
      + F_position
      + F_velocity
      + F_eccentric
      + F_adaptation
```

Then:

```text
F_safe = clamp(F_cmd, F_min, F_max)
Torque_cmd = F_safe * drum_radius
```

All higher-level algorithms are subordinate to the independent safety envelope.

---

## Exercise Definition

Exercises should be data-driven rather than hard-coded into firmware.

Example:

```yaml
exercise:
  id: cable_row
  name: Cable Row

geometry:
  anchor_height: 0.95
  anchor_offset: 0.0

force:
  mode: eccentric
  concentric_kg: 35
  eccentric_multiplier: 1.20

limits:
  max_velocity_mps: 1.0
  max_force_n: 500
  max_rom_m: 1.2

safety:
  spotter: true
  release_threshold: 0.15
```

---

## Telemetry

Every repetition should generate structured telemetry.

```text
timestamp
exercise_id
rep
position[]
velocity[]
acceleration[]
force[]
torque[]
power[]
rom
tempo
left_force
right_force
stability
energy_generated
energy_consumed
assistance
fatigue_score
```

Core derived metrics:

```text
Work   = integral(F dx)
Power  = F * v
Energy = integral(P dt)
```

Bilateral asymmetry example:

```text
S = abs(F_left - F_right) / ((F_left + F_right) / 2)
```

---

## Computing Architecture

### Safety MCU

Responsibilities:

- E-STOP supervision
- torque limits
- watchdog
- critical sensors
- brake control
- safety state machine

Candidates:

- STM32
- TI C2000
- other industrial real-time MCUs

### Real-Time Controller

Responsibilities:

- Force Engine
- servo communication
- state estimation
- synchronized logging
- deterministic machine control

### Application Computer

Responsibilities:

- UI
- exercise library
- profiles
- history
- charts
- backend
- networking
- analytics

---

## Communications

Potential machine buses:

- EtherCAT
- CAN-FD
- RS-485
- Ethernet
- SPI for local peripherals

Guiding rule:

```text
Wi-Fi / cloud = data and UX
Deterministic bus = machine control
```

---

## Proposed Stack

### Embedded

- C / C++
- Rust where appropriate

### Control

- FOC
- PID
- feed-forward control
- state estimation

### Application

- Rust / Python / TypeScript
- React + TypeScript
- SQLite initially
- PostgreSQL when multi-user/server requirements justify it

---

## Proposed Repository Structure

```text
gym/
|
|-- README.md
|-- ROADMAP.md
|-- docs/
|   |-- architecture/
|   |-- mechanical/
|   |-- electrical/
|   |-- control/
|   |-- safety/
|   `-- biomechanics/
|
|-- firmware/
|   |-- safety-controller/
|   |-- sensors/
|   `-- actuator-controller/
|
|-- control/
|   |-- force-engine/
|   |-- estimator/
|   |-- trajectory/
|   `-- simulation/
|
|-- hardware/
|   |-- cad/
|   |-- electrical/
|   |-- pcb/
|   `-- bom/
|
|-- software/
|   |-- backend/
|   |-- frontend/
|   `-- api/
|
|-- exercises/
|   |-- schemas/
|   |-- presets/
|   `-- validation/
|
|-- data/
|   |-- telemetry/
|   `-- calibration/
|
|-- simulator/
`-- tests/
    |-- safety/
    |-- control/
    |-- integration/
    `-- hardware-in-loop/
```

---

## MVP

The first prototype should **not** attempt to build the full island.

Build one instrumented tower first:

```text
Adjustable Pulley
       O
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

Minimum hardware:

- one motor/generator
- one cable
- one adjustable output point
- encoder
- load / torque sensing
- safety controller
- E-STOP
- application computer or display

MVP force modes:

1. Constant
2. Elastic
3. Eccentric
4. Isokinetic
5. Spotter

The MVP succeeds when it can:

- produce repeatable cable force
- measure cable position and velocity
- control torque safely
- detect movement direction
- alter force during a repetition
- stop safely under fault
- log synchronized telemetry
- demonstrate measurable regeneration

---

## Engineering Principles

### Physics first

The architecture follows the physics.

### Safety first

No training feature has priority over deterministic safe shutdown.

### Software-defined resistance

Load is programmable.

### Mechanical neutrality

The unpowered mechanism should be inherently stable.

### Regenerate before dissipating

Recover usable energy before converting it into heat when practical.

### Measure everything useful

Every meaningful movement should produce telemetry.

### Universal hardware, specialized software

One mechanical platform should become many training machines through software.

---

## North Star

A user enters a compact island and chooses an objective:

```text
Train legs, back and chest.
```

The system configures:

- geometry
- force
- range of motion
- force curve
- left/right balance
- safety envelope
- adaptive assistance
- telemetry
- energy recovery

No plate changes. No machine hopping. No fixed resistance profile.

**BlackMamba Training Island** is a biomechanical force synthesizer: a machine that can generate, measure, reshape and recover energy from human movement.

---

**Human power. Programmable resistance. Regenerative movement.**
