# STM32 Sensor Firmware

Embedded C firmware for STM32 microcontrollers that reads temperature and voltage sensors, computes moving averages, and transmits data over UART.

## Features
- Reads ADC values from temperature and Vdda sensors
- Computes moving average of N samples
- Logs sensor data via UART for monitoring
- Tracks min and max sensor readings