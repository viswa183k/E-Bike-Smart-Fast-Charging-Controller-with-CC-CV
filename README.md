# E-Bike Smart Fast-Charging Controller (CC–CV)

This project implements a smart charging controller for e-bike batteries using Constant-Current / Constant-Voltage (CC–CV) logic. The system regulates charging current during the bulk phase and switches to constant-voltage near full charge while monitoring temperature to prevent unsafe conditions.

## Features
- CC–CV charging control logic
- Battery voltage, current, and temperature monitoring
- Automatic mode switching near full charge
- Thermal safety cutoff to protect cells

## Hardware Required
- Arduino board
- Voltage divider for battery sensing
- Current sensor (e.g., ACS712/INA219)
- NTC temperature sensor
- PWM-controllable charger stage

## Notes
- This is a control prototype for learning and testing.
- Use certified chargers and proper isolation for real packs.

---

👨‍💻 **Author:** K.Viswanadh
