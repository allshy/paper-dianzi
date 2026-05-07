# Embedded STM32 Wearable Thesis Guide

Use this guide when the thesis topic involves electronics engineering, embedded systems, STM32, single-chip microcontrollers, smart bracelets/watches, pulse/heart-rate/blood-oxygen measurement, sensors, BSP drivers, HAL/LL firmware, .ioc files, schematics, PCB/electrical modules, or physical prototype testing.

## Reference Paper Pattern

The local STM32 wearable samples follow a hardware-first electronics thesis pattern:

1. Introduction
2. Related technology / application principle / overall design
3. Hardware system design
4. Software system design
5. System test, debugging, and result analysis
6. Conclusion and outlook

Do not force a web/software-engineering pattern such as database design, business workflows, controllers, services, ER diagrams, or API endpoint tables unless the user's actual project contains those parts and the school requires them.

## Preferred Chapter Structure

For STM32 smart bracelet / smart watch / pulse oximeter projects, prefer this structure unless the school template says otherwise:

```text
Chapter 1 Introduction
1.1 Research background and significance
1.2 Domestic and international research status
1.3 Main research content
1.4 Thesis organization

Chapter 2 System Requirements, Overall Scheme, and Key Technologies
2.1 Functional requirements
2.2 Performance and reliability requirements
2.3 Overall system scheme
2.4 Main controller and key device selection
2.5 Relevant principles: PPG, pulse/SpO2, step counting, fall detection, Bluetooth/GPS/display as applicable

Chapter 3 Hardware System Design
3.1 STM32 minimum system
3.2 Power supply and charging/power-management module
3.3 Heart-rate / SpO2 / pulse acquisition module
3.4 Motion detection module
3.5 Display and key/input module
3.6 Bluetooth / serial / GPS / communication module
3.7 Buzzer / vibration / alarm module if present
3.8 Pin assignment and interface summary

Chapter 4 Software System Design
4.1 Software development environment and overall architecture
4.2 System initialization and main program flow
4.3 Sensor driver and data acquisition flow
4.4 Signal processing algorithm: filtering, peak detection, thresholding, averaging, calibration, or compensation as supported
4.5 Motion/step/fall detection algorithm if present
4.6 Display interface and interaction logic
4.7 Communication protocol and data upload flow
4.8 Low-power mode, timing, task scheduling, RTOS/LVGL integration if present

Chapter 5 System Test and Result Analysis
5.1 Test environment and instruments
5.2 Hardware module test
5.3 Sensor acquisition stability test
5.4 Heart-rate / SpO2 / pulse comparison test
5.5 Display and interaction test
5.6 Communication test
5.7 Power consumption / endurance test if evidence exists
5.8 Result analysis and limitations

Chapter 6 Conclusion and Outlook
```

## Evidence Priority For Embedded Projects

Prefer evidence in this order:

1. STM32CubeMX `.ioc`, Keil/IAR/CMake project files, linker/startup files
2. `Core/Src`, `Core/Inc`, `main.c`, interrupt handlers, timer/ADC/I2C/SPI/UART initialization
3. BSP, driver, HAL/LL integration, sensor modules, display/LVGL/UI files, RTOS tasks
4. Schematic, PCB, pin table, BOM, wiring notes, datasheets, module manuals
5. Algorithm files for heart rate, SpO2, step counting, fall detection, filtering, calibration
6. Test logs, serial output, oscilloscope/multimeter records, screenshots, photos, measurement tables
7. Existing thesis draft and reference papers

The existing draft and reference papers provide writing style and structure, not facts about the user's project. A claim about a module, chip, pin, accuracy value, power consumption, or test result must be supported by the user's project evidence or explicitly marked as a proposed/placeholder item requiring manual verification.

## Hardware Section Writing Pattern

Write each hardware module in this order:

1. Role of the module in the whole system
2. Device/chip selection and reason
3. Working principle
4. STM32 interface method: GPIO, ADC, I2C, SPI, UART, timer, interrupt, DMA, PWM, etc.
5. Key circuit or wiring description
6. Pin assignment or signal direction when available
7. Design constraints: power, noise, sampling stability, portability, size, or safety

Avoid unsupported circuit claims. If the schematic is missing, write from observed code/pin configuration and say that the circuit description is based on module wiring and firmware configuration.

## Software Section Writing Pattern

Write embedded software as program flow and module cooperation:

- System clock, peripheral initialization, GPIO, timers, ADC, I2C/SPI/UART, display, sensors
- Main loop or RTOS task scheduling
- Sensor data acquisition, buffering, filtering, thresholding, peak extraction
- Algorithm output conversion and abnormal-value handling
- Display update and key/touch interaction
- Communication packet format and transmission flow
- Low-power entry/exit and wakeup conditions if present

Avoid web-style descriptions such as controller-service-dao layering unless present in the actual project.

## Figure And Table Plan

Prefer engineering figures:

- System overall block diagram
- Hardware structure block diagram
- STM32 minimum system schematic
- Sensor module schematic or connection diagram
- Power module schematic
- Peripheral pin assignment table
- Main program flowchart
- Data acquisition flowchart
- Heart-rate / SpO2 / pulse algorithm flowchart
- Task scheduling or RTOS flow diagram
- Test environment photo/table
- Measurement comparison and error analysis table

Use black/gray engineering style for thesis diagrams. Keep diagrams supported by the code, schematic, or supplied module information.

## Test Chapter Rules

Allowed tests include:

- Module power-on and communication checks
- Display/key/Bluetooth/GPS/UART functional tests
- Sensor acquisition stability and waveform observation
- Heart-rate/SpO2/pulse comparison against a reference device
- Step/fall/temperature/alarm scenario tests
- Power consumption/endurance measurements when real data exists

Never fabricate accuracy, error percentage, endurance, sampling frequency, or measurement comparison data. If the user has no measured data, create a test plan and a blank/placeholder table clearly marked for manual measurement.

## Language Style

Use a Chinese undergraduate electronics thesis style:

- More "本系统采用/本文设计/该模块主要实现/通过测试表明"
- Less product-marketing language
- Explain chip/module principles before implementation details
- Discuss limitations conservatively
- Treat innovation as engineering integration, portability, modular design, measurement stability, or practical application value
