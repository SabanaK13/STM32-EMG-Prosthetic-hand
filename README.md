# EMG-Controlled Prosthetic Hand Using STM32

A B.Tech final-year team project (2023–2024) that built a hand prototype driven by muscle activity. The team documented an assembled prototype and reported five-finger movement, object grasping, and writing demonstrations.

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

This repository contains a project overview. Firmware, schematics, and prototype media are pending source review and attribution.
