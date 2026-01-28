# STM32 APPS Control Unit – Formula Student

> Embedded safety-critical control software developed for a Formula Student vehicle.

This project implements an **STM32-based Accelerator Pedal Position Sensor (APPS) Control Unit** developed for a Formula Student vehicle.  
The system reads dual pedal sensors via ADC, performs safety-critical checks, and transmits processed data and fault status to the motor controller over **CAN Bus**.

---

## Project Overview

- Dual APPS sensor acquisition using ADC1 and ADC2
- Voltage scaling and pedal position calculation
- Formula Student–compliant **implausibility detection**
- Short-circuit and out-of-range sensor fault detection
- Real-time CAN communication with motor controller
- Bare-metal embedded development using STM32 HAL

---

## Hardware & Technologies

- **Microcontroller:** STM32 (HAL Library)
- **Programming Language:** C
- **IDE:** STM32CubeIDE
- **Communication:** CAN Bus
- **Peripherals:**
  - ADC (12-bit)
  - CAN
  - UART (debug)

---

## System Logic

### ADC Acquisition
- Two independent pedal sensors are sampled using ADC1 and ADC2
- 12-bit resolution (0–4095)
- ADC values are converted to voltage and scaled using a voltage divider coefficient

---

### Pedal Position Calculation
- Sensor voltages are mapped to a 0–100% pedal position range
- Output is clamped to prevent invalid values

---

### Sensor Range Validation
- Each sensor is continuously monitored against defined minimum and maximum voltage limits
- Out-of-range values are flagged as sensor faults

---

### Implausibility Detection (Formula Student Rule Compliant)

- Percentage difference between APPS1 and APPS2 is monitored
- If the difference exceeds **10%** continuously for **100 ms**, an implausibility fault is latched
- Latched faults are reported via CAN status bits

---

### Short-Circuit Detection

- If both sensor voltages remain nearly identical within a defined tolerance
- A short-circuit condition is suspected after 100 ms persistence
- Fault status is transmitted via CAN

---

## CAN Message Format

| Byte | Description |
|-----|-------------|
| 0 | APPS1 Position (%) |
| 1 | APPS2 Position (%) |
| 2 | ADC1 LSB |
| 3 | ADC1 MSB |
| 4 | ADC2 LSB |
| 5 | ADC2 MSB |
| 6 | Status Byte |
| 7 | Reserved |

### Status Byte Bit Definition

- **Bit 0:** Implausibility latched
- **Bit 1:** Sensor 1 fault
- **Bit 2:** Sensor 2 fault
- **Bit 3:** Short-circuit suspected
- **Bit 4:** Pedal fully released

---

## Timing

- Main control loop period: **10 ms**
- Real-time ADC sampling, fault checks, and CAN transmission

---

## Safety Concept

- Fail-safe oriented software design
- Fault latching with persistence timing
- Dual sensor cross-validation
- Torque limiting and shutdown actions are delegated to the motor controller

---

## Project Structure

core->source->main.c
