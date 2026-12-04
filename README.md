# EMG-Controlled Prosthetic Hand Using STM32

My team and I built a prosthetic hand prototype controlled by muscle activity for our final-year B.Tech project (2023–2024). We documented the assembled prototype, five-finger movement, object grasping, and writing demonstrations.

## System design

| Function | Hardware and interface |
| --- | --- |
| Muscle-signal acquisition | EMG electrodes and instrumentation amplifier feeding the microcontroller ADC |
| Processing | STM32G474RE with an Arm Cortex-M4 core |
| Finger and wrist actuation | MG90S servos driven by PWM |
| Temperature sensing | DS18B20 over 1-Wire |
| User feedback | OLED display over I²C |

## Validation

The project presentation describes checks of EMG signal quality, peripheral integration, and servo motion. Quantitative latency, torque, and durability measurements are unavailable in this write-up.

## Repository contents

- [System architecture](docs/architecture.md) — circuit connections, signal flow, and hardware interfaces.
- [Prototype validation](docs/prototype-validation.md) — prototype photo, demonstrations, and testing notes.

The original firmware and schematic files are pending source review and attribution.
