# Paper Dianzi Skills

This repository contains Codex skills adapted for electronics, embedded systems, STM32, and smart bracelet / smart watch undergraduate thesis writing.

## Skills

- `skills/academic-paper-strategist`
  - Plans an evidence-backed thesis from a real embedded project.
  - Uses STM32/electronics mode when the project involves `.ioc`, HAL/LL, BSP drivers, sensors, LVGL, RTOS, schematics, pin tables, or physical prototype tests.
  - Prefers the structure used by STM32 wearable reference papers: introduction, related technology and overall scheme, hardware design, software design, testing, and conclusion.

- `skills/academic-paper-composer`
  - Writes and finalizes thesis content from the strategist handoff.
  - Uses hardware-module and firmware-flow writing patterns for STM32 projects.
  - Avoids web/software-engineering sections such as ER diagrams, database design, controllers, services, and API tables unless the actual project contains them.

## STM32 Thesis Mode

The shared guide is:

```text
references/embedded-stm32-wearable-thesis-guide.md
```

It covers:

- preferred chapter structure for STM32 smart bracelet/watch and pulse oximeter papers
- embedded project evidence priority
- hardware module writing pattern
- software flow writing pattern
- engineering figure and table plan
- real test and result-analysis rules
- Chinese undergraduate electronics thesis style

## Usage

Install or copy each skill directory into your Codex skills directory, then restart Codex.

Example prompt:

```text
请使用 $academic-paper-strategist，基于我的 STM32 智能手环项目，按照电子专业论文思路规划毕业论文。
```

Then:

```text
请使用 $academic-paper-composer，根据 strategist 的规划继续撰写硬件设计、软件设计和测试章节。
```
