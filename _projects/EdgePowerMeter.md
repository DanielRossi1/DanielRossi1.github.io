---
layout: page
title: EdgePowerMeter
description: A High-Precision Power Profiling Tool for Edge AI Benchmarking
img: assets/img/projects/EdgePowerMeter/prototype/prototype.jpg
importance: 2
category: tools
related_publications: false
---

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/EdgePowerMeter/prototype/prototype.jpg" title="EdgePowerMeter Setup" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    The EdgePowerMeter hardware interface connected to an NVIDIA Jetson Nano for real-time power analysis.
</div>

## Abstract

**EdgePowerMeter** is an open-source hardware and software instrument for measuring the power consumption of embedded AI systems. A custom **ESP32-C3 + INA226** acquisition board streams voltage, current and power to a **PySide6** desktop application, which correlates power draw with inference throughput. It reports the metrics that matter when a model has to run on a battery: **Joules per inference**, **inferences per Joule** and **FPS/Watt**.

Version **2.x** rewrote the firmware and the desktop application. It added a device-clock time base, a dedicated benchmark mode, power-supply quality analysis and an **Automation API with an MCP server**, so that AI agents and scripts can run measurement campaigns on their own.

## Hardware

- **INA226** high-precision current and power monitor (I²C) on a 0.01 Ω shunt.
- **ESP32-C3** RISC-V microcontroller with native USB-Serial.
- **DS3231** real-time clock for accurate timestamps, synchronizable with the PC.
- **SSD1306** OLED display (128×32) for live readings.
- Remote configuration of the INA226 averaging and conversion times, with presets from about 2 Hz to about 900 Hz, saved on the device.

Firmware 2.x uses a binary protocol with **device-clock microsecond timestamps** and **sequence numbers**. Sample spacing, energy and spectrum are therefore not distorted by USB or PC latency, and lost samples are detected.

## Desktop Application

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/EdgePowerMeter/screenshots/live.png" title="Live page" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/EdgePowerMeter/screenshots/analysis-benchmark.png" title="Benchmark tab" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Left: live voltage, current and power plots with running energy totals. Right: benchmark tab computing energy per inference and FPS/W (simulated demo data).
</div>

The application is organized in five pages: **Live**, **Analysis**, **Device**, **Settings** and **About**.

- **Live acquisition**: three synchronized plots with peak-preserving decimation, which stay smooth after hours at about 1 kHz. Every acquisition is recorded continuously to a crash-safe CSV file.
- **Markers**: events marked during a run split it into segments, each with its own duration, energy, average and peak power.
- **Benchmark mode**: energy per inference, inferences per Joule and FPS/W, computed for a selection or a segment, also net of the idle power.
- **Power-supply quality**: ripple, RMS noise, load regulation and settling time of the supply rail, plus a frequency spectrum to spot periodic bursts, throttling cycles and regulator ripple.
- **Calibration**: shunt value, current zero, voltage and current gain and offset.
- **Export**: CSV import and export, and PDF reports with vector charts, statistics, markers and benchmark results.
- **5 languages** (English, Italian, Spanish, French, German), packaged as snap, .deb and AppImage, with Windows and macOS (including Apple Silicon) builds.

## Automation API and MCP Server

Since **v2.1**, EdgePowerMeter can be driven by AI agents and scripts. It exposes a localhost HTTP API protected by a token, and an **MCP server** with 38 tools: start and stop acquisition, measure, place markers, compute statistics and energy benchmarks, analyze the spectrum, render plots, and save and compare runs. A **headless mode** runs the whole measurement pipeline without a window, which makes unattended benchmark campaigns on edge devices straightforward.

```bash
claude mcp add edgepowermeter -- edgepowermeter --mcp
```

## Experimental Utility

The tool is used to benchmark edge accelerators, including the NVIDIA Jetson family and Raspberry Pi, for:

- **Energy per inference**: comparing architectures and precisions (e.g., INT8 vs FP16) by the energy they actually spend.
- **Thermal throttling analysis**: relating power drops to thermal events.
- **Idle vs load profiling**: measuring the baseline consumption of carrier boards and subtracting it from the inference cost.

## Resources

<div class="repositories d-flex flex-wrap flex-md-row flex-column justify-content-between align-items-center">
    <div class="repo p-2 text-center">
        <a href="https://github.com/DanielRossi1/EdgePowerMeter" class="btn btn-primary z-depth-1">
            <i class="fab fa-github"></i> View Code
        </a>
    </div>
</div>
