# Project Grounding Rules

Use this reference whenever the final thesis must match the real software project.

## Sources Of Truth

Use, in order:

1. build/config files
2. SQL schema / migrations
3. entities / DTOs
4. controllers / services / repositories
5. project docs
6. the old draft, only after cross-checking

## Forbidden Fabrication

Do not invent:
- modules
- interfaces
- database tables / fields
- performance data
- throughput / latency / P95
- user scale
- deployment scale
- security certifications
- test screenshots or logs

## Conservative Writing Rules

- Downgrade unsupported "innovation" into engineering highlights.
- Do not claim production validation without evidence.
- If testing is manual, say so plainly.
- If no stress test exists, omit benchmark-style claims.

## Figure/Table Rules

- Redraw unsupported or colorful figures.
- Keep tables tied to actual schema, workflows, or verifiable test cases.
- Do not use diagrams that cannot be traced back to the project.

## Embedded STM32 Evidence Rules

For electronics, STM32, smart bracelet/watch, pulse, heart-rate, SpO2, and sensor projects, prefer project evidence in this order:

1. `.ioc`, startup/linker, Keil/IAR/CMake project files
2. `Core/Src`, `Core/Inc`, `main.c`, interrupt handlers, HAL/LL peripheral initialization
3. BSP, device drivers, sensor modules, display/LVGL/UI code, RTOS tasks
4. Schematics, PCB files, pin tables, BOM, wiring notes, datasheets
5. Algorithm files for PPG, heart rate, SpO2, filtering, step counting, fall detection, calibration
6. Test logs, serial output, prototype photos, measurement tables, oscilloscope/multimeter records
7. Existing draft and reference papers

Reference papers can guide chapter structure and writing style, but they are not evidence for the user's hardware, pins, algorithms, accuracy, power consumption, or test data.
