# System Architecture

The STM32G474RE coordinates two functions in the B.Tech team's prototype. It reads the analog electromyography (EMG) signal and controls finger and wrist servos. It also reads a digital temperature sensor and shows the reading on an OLED display.

## Functional block diagram

```mermaid
flowchart LR
    EMG["EMG acquisition and signal conditioning"] -->|"Analog input to ADC"| MCU["STM32G474RE"]
    MCU -->|"PWM"| Servo["MG90S finger and wrist servos"]
    Temp["DS18B20 temperature sensor"] -->|"1-Wire via GPIO"| MCU
    MCU -->|"I2C"| OLED["OLED display"]
```

## EMG control and actuation

The electrodes pick up small voltage changes when a muscle contracts. The EMG front end amplifies and conditions that signal. In Figure 4.1, the module's SIG wire goes to PC1 on the STM32 and its ground goes to circuit ground. The STM32's ADC converts the analog voltage into samples the firmware can use. The firmware maps the detected muscle activity to servo commands.

Each MG90S servo has separate signal, power, and ground connections. The STM32 supplies the PWM control signal, and the pulse width sets the servo's target angle. The presentation describes a separate supply for the motors, so the control pins carry commands while the external supply provides motor current. The motor supply and controller need a common ground for the control signal to have a shared voltage reference. The [prototype validation page](prototype-validation.md) covers the hand movements and tasks reported by the team.

## Temperature sensing and display

The DS18B20 has power, ground, and a bidirectional DQ data line. Figure 4.1 routes DQ to PC2. The STM32 uses this 1-Wire connection to request a temperature conversion and read the digital result. It then sends the reading to the OLED over I²C. SDA carries data and SCL carries the clock. The circuit description specifies 3.3 V for the sensor and display.

## Implementation details

PC1 and PC2 are connections traced from Figure 4.1. The project documents describe the OLED's I²C signals and the servo PWM connections by function. The firmware and board configuration are needed to confirm the physical prototype's pin assignments, PWM timer settings, and how EMG readings were mapped to motion.

## Project references

- B.Tech team report, Chapter 4, Figure 4.1 and circuit explanation (printed pages 29–31).
- Final project presentation, slides 28–29.
