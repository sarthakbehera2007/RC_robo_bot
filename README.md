# FlySky FS-i6X 4WD RC Robo Racer

A 4WD radio-controlled robotic car built using a FlySky FS-i6X transmitter, compatible receiver, four DC motors, two BTS7960 motor drivers, battery, and buck converter.

## Project Overview

This project focuses on building a wireless 4-wheel-drive RC Robo Racer using a FlySky radio-control system.

The four DC motors provide the driving force, while two BTS7960 motor drivers control the left and right motor pairs.

**No ESP32, Arduino, or microcontroller is used in this project.**

> **Important:** The FlySky receiver produces RC PWM signals, while BTS7960 modules require motor-control PWM and direction inputs. An RC-compatible dual motor controller or signal interface is required between the receiver and BTS7960 modules. The receiver cannot directly drive BTS7960 inputs.

## Features

- FlySky FS-i6X wireless remote control
- Four-wheel-drive configuration
- Four DC geared motors
- Two BTS7960 high-current motor drivers
- Battery-powered operation
- Buck converter for regulated receiver power
- Forward and reverse drive
- No ESP32 or Arduino

## Components Required

| Component | Quantity |
|---|---:|
| FlySky FS-i6X transmitter | 1 |
| Compatible FlySky receiver | 1 |
| BTS7960 motor driver | 2 |
| DC geared motors | 4 |
| 4WD RC car chassis | 1 |
| Battery | 1 |
| DC-DC buck converter | 1 |
| RC-compatible motor controller / signal interface | 1 |
| Power switch | 1 |
| Suitable fuse and wiring | As required |

<img width="1600" height="1200" alt="d45932e4-5322-4049-a542-8fcb7c26a06f" src="https://github.com/user-attachments/assets/e0b724f3-5014-4a43-ba56-0d3c946c22fb" />


## System Architecture

```text
       FlySky FS-i6X Transmitter
                   |
                   | 2.4 GHz
                   v
          FlySky Receiver
                   |
             RC PWM Signals
                   |
                   v
       RC Motor Controller /
          Signal Interface
                   |
          +--------+--------+
          |                 |
          v                 v
     BTS7960 #1        BTS7960 #2
       (Left)            (Right)
          |                 |
      +---+---+         +---+---+
      |       |         |       |
     FL      RL        FR      RR
      DC      DC        DC      DC
     Motor  Motor     Motor   Motor
```

## Motor Connections

| Motor Driver | Motor Connections |
|---|---|
| BTS7960 #1 | Front-left + Rear-left |
| BTS7960 #2 | Front-right + Rear-right |

Connect the two motors on each side in parallel, after checking their voltage and combined stall-current requirements.

If one motor rotates in the wrong direction due to its mounting orientation, reverse that motor's polarity.

## Power Supply

```text
             Main Battery
                  |
          +-------+-------+
          |               |
          v               v
      BTS7960 #1       BTS7960 #2
          |               |
       Left Motors     Right Motors

             Main Battery
                  |
             Buck Converter
                  |
           Receiver / Control
           (Rated voltage)
```

- Use a battery suitable for the motors and drivers.
- Set the buck converter output to the receiver's specified voltage.
- Connect signal grounds between the receiver, motor controller, and BTS7960 logic.
- Install a suitable fuse near the battery.
- Never connect battery voltage directly to the receiver.

## Working Principle

1. The FlySky FS-i6X transmitter sends wireless control commands.
2. The receiver obtains the commands and outputs RC PWM signals.
3. An RC-compatible motor controller or signal interface converts those signals into the control signals required by the BTS7960 modules.
4. BTS7960 #1 controls the two left-side motors.
5. BTS7960 #2 controls the two right-side motors.
6. The four motors drive the vehicle.

## Steering Configuration

This build uses a 4WD drive arrangement.

The BTS7960 drivers control the drive motors only. They do not operate a conventional front-wheel steering linkage.

If remote front-wheel steering is required, a separate steering actuator and controller are needed.

## Repository Structure

```text
FlySky-4WD-RC-Robo-Racer/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── circuit/
│   ├── complete-circuit.png
│   ├── motor-driver-connections.png
│   └── power-supply-connections.png
│
├── images/
│   ├── chassis.jpg
│   ├── flysky-transmitter.jpg
│   ├── receiver.jpg
│   ├── bts7960-drivers.jpg
│   └── completed-robot.jpg
│
├── docs/
│   ├── components-list.md
│   ├── wiring-guide.md
│   ├── power-system.md
│   └── working-principle.md
│
└── videos/
    └── demo-link.md
```

## Safety Precautions

- Verify motor voltage and stall current before connecting the motors.
- Ensure the combined current of each parallel motor pair is within the driver's actual operating and thermal limits.
- Check battery polarity before powering the circuit.
- Use appropriate wire thickness, connectors, and fuses.
- Keep the wheels lifted during initial testing.
- Configure the receiver failsafe to stop the motors when the radio signal is lost.
- Do not connect receiver PWM outputs directly to BTS7960 motor-control inputs.

## Future Improvements

- Add a proper RC-compatible steering mechanism.
- Improve chassis stability and weight distribution.
- Add a battery-voltage monitor.
- Add a dedicated RC dual-motor controller.
- Improve motor cooling and wiring protection.

## Author

**Sarthak Kumar Behera**

GitHub: [@sarthakbehera2007](https://github.com/sarthakbehera2007)

---

*Project Category: IoT & Robotics | RC Robotics | 4WD Robo Racer*
