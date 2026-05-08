# Embedded Electronics Thesis Guide

Use this guide when the thesis topic involves electronics engineering, embedded systems, STM32, LPC/NXP/ARM MCUs, single-chip microcontrollers, wearable devices, smart vehicles, smart homes, medical/health instruments, sensors, actuators, wireless communication, IoT modules, BSP drivers, HAL/LL firmware, RTOS, LVGL/STemWin, schematics, PCB/electrical modules, or physical prototype tests.

This guide is based on the local embedded-paper samples under `嵌入式论文/`. Treat those samples as writing-pattern references only. They do not prove facts about the user's project.

## Core Pattern

Embedded/electronics papers are hardware-first and prototype-centered. Prefer this logic:

1. Problem background and design objective
2. Requirement analysis, key technologies, and overall scheme
3. Hardware system design
4. Software/firmware system design
5. System test, debugging, and result analysis
6. Conclusion and outlook

Do not force a web/software-engineering pattern such as database design, ER diagrams, controllers/services, API endpoint tables, or business workflow analysis unless the actual project contains those parts.

## Choose The Paper Shape

Use the full undergraduate-thesis shape for graduation manuscripts:

```text
Chapter 1 Introduction
1.1 Research background and significance
1.2 Domestic and international research status
1.3 Main research content
1.4 Thesis organization

Chapter 2 Requirements, Key Technologies, and Overall Scheme
2.1 Functional requirements
2.2 Performance, reliability, and power requirements
2.3 Overall system scheme
2.4 Main controller and device selection
2.5 Key principles: sensor principle, bus protocol, signal processing, RTOS/UI/cloud communication as applicable

Chapter 3 Hardware System Design
3.1 Main controller minimum system
3.2 Power supply, charging, and voltage conversion module
3.3 Sensor acquisition modules
3.4 Actuator/control modules
3.5 Display, key, touch, buzzer, alarm, or human-machine interaction module
3.6 Bluetooth/WiFi/GPS/4G/UART/CAN/RS485 communication module
3.7 Expansion, storage, debugging, or protection circuits if present
3.8 Pin assignment, interface, and signal-direction summary

Chapter 4 Software/Firmware System Design
4.1 Development environment and firmware architecture
4.2 System initialization and main program flow
4.3 Peripheral driver and data acquisition flow
4.4 Sensor data processing or control algorithm
4.5 Display and interaction logic
4.6 Communication protocol and data upload/control flow
4.7 RTOS task scheduling, timing, interrupts, DMA, or low-power mode if present
4.8 Mobile APP/cloud/upper-computer design only if the project actually includes it

Chapter 5 System Test And Result Analysis
5.1 Test environment, instruments, and test method
5.2 Hardware module power-on and communication test
5.3 Software download, driver, and interface test
5.4 Soft-hardware joint debugging
5.5 Sensor/control/function scenario tests
5.6 Measurement comparison, error analysis, stability, or accuracy test when real data exists
5.7 Power consumption/endurance or reliability test when real data exists
5.8 Limitations and improvement analysis

Chapter 6 Conclusion And Outlook
```

Use the short journal-style shape only when the deliverable is an article or the user's sample requires it:

```text
0 Introduction
1 Overall design / working principle
2 Hardware system design
3 Software system design
4 Experiment, debugging, and result analysis
5 Conclusion
```

## Abstract And Keywords Pattern

Write the Chinese abstract as one compact paragraph:

- problem or application background
- system objective
- main controller and key modules
- data acquisition/control/display/communication path
- implementation and test result summary
- conservative application value

Good keyword sets usually contain: platform/chip, object, key sensor/module, communication method, main function. Example pattern: `STM32; 智能手环; MAX30102; 蓝牙通信; 心率检测`.

Never copy accuracy, power, endurance, confidence interval, or sample-size claims from reference papers. Use only the user's measured data.

## Evidence Priority

Prefer evidence in this order:

1. STM32CubeMX `.ioc`, MCUXpresso/Keil/IAR/CMake project files, linker/startup files
2. `Core/Src`, `Core/Inc`, `main.c`, interrupt handlers, timers, ADC, I2C, SPI, UART, CAN, PWM, DMA, GPIO initialization
3. BSP, drivers, HAL/LL integration, sensor modules, display/LVGL/STemWin/UI files, RTOS tasks
4. Schematics, PCB, pin tables, BOM, wiring notes, module datasheets, device manuals
5. Algorithm files for filtering, thresholding, peak detection, step counting, fall detection, control strategy, calibration, or compensation
6. Test logs, serial output, oscilloscope/multimeter records, screenshots, photos, measurement tables
7. Existing draft and local reference papers

A claim about a chip, module, pin, protocol, sampling frequency, accuracy, power consumption, range, latency, or test result must be supported by project evidence or explicitly marked as a manual-measurement placeholder.

## Hardware Chapter Rules

Write each hardware module in this order:

1. Module role in the whole system
2. Device/chip selection and reason
3. Working principle
4. Interface with the MCU: GPIO, ADC, I2C, SPI, UART, timer, interrupt, DMA, PWM, CAN, etc.
5. Key circuit or wiring description
6. Pin assignment, signal direction, voltage level, and pull-up/filter/protection details when available
7. Design constraints: power, noise, sampling stability, real-time response, portability, size, safety, or maintainability

For MCU minimum-system sections, cover only what evidence supports: clock/crystal, reset, power, SWD/JTAG download, boot mode, decoupling, GPIO resources, and peripheral allocation.

If no schematic exists, write from code/pin configuration and state that the circuit description is based on module wiring and firmware configuration. Do not invent resistors, capacitors, power rails, or pin numbers.

## Software Chapter Rules

Write firmware as program flow and module cooperation, not as web layering:

- system clock and peripheral initialization
- main loop, interrupt flow, timer cycle, or RTOS task scheduling
- sensor acquisition, buffering, filtering, thresholding, calibration, and abnormal-value handling
- actuator control, alarm logic, motor/servo/relay/PWM output, or control strategy
- display refresh, key/touch/menu interaction, and UI state switching
- communication packet format, AT commands, cloud data points, serial parsing, Bluetooth/WiFi/GPS upload, or upper-computer protocol
- low-power entry/exit, watchdog, timeout, retry, and fault handling if present

Only include mobile APP, cloud platform, LabVIEW, Android, or upper-computer chapters when the real project contains them. In that case, explain them as extensions of device communication, not as a separate web business system.

## Figures And Tables

Prefer engineering figures and tables:

- system overall block diagram
- hardware structure block diagram
- MCU minimum system schematic or connection diagram
- power/charging/voltage conversion circuit
- sensor, display, communication, motor, relay, buzzer, and alarm module circuits
- pin assignment and peripheral allocation table
- main program flowchart
- acquisition/control/communication flowchart
- algorithm flowchart
- RTOS task or timing diagram
- physical prototype, module assembly, debugging, or interface screenshot
- measurement comparison and error-analysis table
- function-test and soft-hardware joint-debugging table

Use black/gray engineering style for thesis diagrams. Captions should be factual: "系统总体框图", "主程序流程图", "心率检测流程图", "蓝牙通信测试结果". Avoid decorative icons and marketing graphics.

## Test Chapter Rules

Allowed tests include:

- module power-on and short/open-circuit check
- program compilation, download, and startup check
- display/key/touch/LED/buzzer/motor/relay functional tests
- Bluetooth/WiFi/GPS/UART/CAN communication tests
- sensor acquisition stability and waveform observation
- comparison against reference devices or known input values
- step/fall/temperature/humidity/air-quality/alarm/control scenario tests
- power consumption/endurance measurements when real data exists
- soft-hardware joint debugging with prototype photos or screenshots

Use concrete test tables when data exists:

```text
Test item | Test condition | Expected result | Actual result | Conclusion
Measurement group | Reference value | System value | Absolute error | Relative error
Function scenario | Operation step | Device response | Display/communication result | Pass/fail
```

Never fabricate accuracy, error percentage, endurance, sampling frequency, number of testers, or comparison-device data. If no measured data exists, create a test plan and blank table clearly marked for manual measurement.

## Quality Bar

Good embedded thesis writing should:

- make the physical signal path clear: environment/body/action -> sensor -> MCU peripheral -> algorithm/control -> display/communication/actuator
- connect every module to the actual MCU interface and program file when possible
- explain why the chosen chip/module satisfies the requirement
- include real circuit, pin, flow, and test evidence
- discuss limitations conservatively
- treat "innovation" as integration, miniaturization, low power, modularity, stability, maintainability, or practical application value

Avoid:

- web-only sections without hardware evidence
- generic "system has high accuracy and stability" claims without data
- copying broad market-background paragraphs from samples
- long datasheet dumps that do not explain the user's design choice
- test chapters that only say "功能正常" without method, condition, or result
- unsupported medical-grade, production-grade, waterproof, safety, or certification claims

## Chinese Style Hints

Use an undergraduate electronics thesis tone:

- "本系统以 ... 为主控芯片"
- "该模块主要用于 ..."
- "通过 ... 接口与主控芯片通信"
- "程序上电后首先完成 ..."
- "测试结果表明，在所设测试条件下 ..."
- "由于缺少 ...，本文仅对 ... 进行功能性验证"

Prefer precise engineering nouns over product promotion. Define English abbreviations on first use, keep chip models exact, use standard units, and keep formulas/tables close to the paragraph that explains them.
