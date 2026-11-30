# PWM Motor Control

A 555 timer circuit that varies the duty cycle of a PWM signal for a DC motor.

## How It Works

```text
Adjustable RC timing network → 555 timer → PWM output
PWM output → MOSFET → DC motor
```

The timing capacitor charges and discharges through different diode paths, so the potentiometer changes the duty cycle. The timer output switches the MOSFET. The motor sees pulses rather than a continuously adjusted supply voltage.

### Functional Blocks

- PWM generator — 555 timer and an adjustable RC timing network.
- Power switching — a BUZ11 MOSFET in the LM555 schematic.
- Inductive load protection — diode across the motor path.

## Design Files

```text
.
├── README.md
├── schematic/       Schematic files
└── pcb/             Altium PCB layout files
    ├── 2d/          PCB layout previews
    └── 3d/          PCB renders
```

## Schematic

- [mach 555.SchDoc](schematic/mach%20555.SchDoc)

## Schematic Overview

![Schematic overview, PWM motor control](schematic/5.png)

## PCB Layout (2D)

- [Altium PCB: PCB1.PcbDoc](pcb/PCB1.PcbDoc)
- [Altium PCB: PCB2.PcbDoc](pcb/PCB2.PcbDoc)

### Board 1

| Top | Bottom |
| --- | --- |
| ![PCB 2D top](pcb/2d/pcb-2d-1-top.svg) | ![PCB 2D bottom](pcb/2d/pcb-2d-1-bottom.svg) |

### Board 2

| Top | Bottom |
| --- | --- |
| ![PCB 2D top](pcb/2d/pcb-2d-2-top.svg) | ![PCB 2D bottom](pcb/2d/pcb-2d-2-bottom.svg) |

The bottom layout is mirrored to show the board as viewed from underneath.

## PCB Render (3D)

### Board 1

| Top | Bottom |
| --- | --- |
| ![PCB 3D top](pcb/3d/pcb-3d-1-top.png) | ![PCB 3D bottom](pcb/3d/pcb-3d-1-bottom.png) |

### Board 2

| Top | Bottom |
| --- | --- |
| ![PCB 3D top](pcb/3d/pcb-3d-2-top.png) | ![PCB 3D bottom](pcb/3d/pcb-3d-2-bottom.png) |

The previews were generated in KiCad from the Altium layout. The 3D views show component bodies where compatible models were available.
