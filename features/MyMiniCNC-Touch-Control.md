---
title: MyMiniCNC Touch Control
description: Standalone ESP32-S3 Touchscreen Pendant for FluidNC
published: true
date: 2026-12-29T17:54:44.183Z
tags: cnc, probe, fluidnc, myminicnc, diagnostics, cam, minicam, smart
editor: markdown
dateCreated: 2026-12-29T17:50:18.547Z
---

# MyMiniCNC Touch Control
## Standalone ESP32-S3 Touchscreen Pendant for FluidNC

![MyMiniCNC Touch Control](https://myminicnc.it/assets/touch-control/home.webp)

MyMiniCNC Touch Control is a standalone touchscreen CNC pendant designed for FluidNC controllers.

Based on an ESP32-S3 and a 7-inch capacitive touchscreen, it is designed to operate without requiring a dedicated PC, smartphone or tablet.

The project combines CNC control, parametric CAM, probing, G-code analysis, diagnostics and toolpath simulation in a single embedded device.

## Hardware specifications

- ESP32-S3 microcontroller
- 7-inch capacitive touchscreen, 800 × 480 pixels
- Waveshare ESP32-S3-Touch-LCD-7 reference hardware
- Scalable touchscreen interface
- 2.4 GHz Wi-Fi connectivity
- MicroSD storage
- XYZ and optional A-axis
- Spindle, laser and hybrid machine profiles
- Up to six CNC machine profiles
- Free firmware

## CNC Machine Control

![CNC Control](https://myminicnc.it/assets/touch-control/control.webp)

- Machine and work coordinates (MPos/WPos)
- FluidNC machine status
- XYZ jogging
- Optional A-axis
- Selectable jogging increments: 0.1, 1 and 10 mm
- Homing
- Workpiece zeroing

## MiniCAM – Spindle

![MiniCAM Spindle](https://myminicnc.it/assets/touch-control/cam.webp)

Integrated parametric CAM designed to prepare common machining operations directly from the touchscreen.

Supported operation types:

- Surface facing
- Rectangular pockets
- Circular pockets
- Rectangular contours
- Circular contours
- Single-hole drilling
- Hole arrays
- Slot machining

Machining parameters include cutting depth, depth per pass, feed rate, stepover, tool diameter compensation and safe Z height.

## MiniCAM – Laser

![MiniCAM Laser](https://myminicnc.it/assets/touch-control/laser.webp)

Dedicated laser machining interface with:

- Rectangular paths
- Circular paths
- Raster filling
- Material testing patterns
- Adjustable laser power
- Feed rate and number of passes

## SmartProbe

![SmartProbe](https://myminicnc.it/assets/touch-control/probe.webp)

A dedicated interface for probing, workpiece setup and measurement.

The SmartProbe menu includes:

- Z-axis zeroing
- Hole center
- External X measurement
- External Y measurement
- Internal diameter
- Workpiece center
- X-edge detection
- Y-edge detection
- Tool length measurement
- Workpiece alignment
- Surface flatness measurement

Measurement calculations and automated probing routines are undergoing validation.

## Digital Twin

![Digital Twin](https://myminicnc.it/assets/touch-control/twin.webp)

Integrated graphical toolpath visualization and simulation.

- Animated XY toolpath
- Virtual XYZ coordinates
- Machining pass indication
- Progress monitoring
- Estimated machining time
- Adjustable simulation speed
- PLAY, HOLD and STOP controls

The simulation is designed to help users review machining paths before operating the physical CNC machine.

## Tool Library

![Tool Library](https://myminicnc.it/assets/touch-control/tools.webp)

Integrated library with up to 24 editable tool profiles.

- Flat end mills
- V-bits
- Tapered cutters
- Drill bits
- Tool diameter and geometry
- Number of flutes
- Spindle speed
- Feed rates
- Depth per pass
- Stepover

Tool profiles can be selected directly from MiniCAM.

## Graphical Workpiece Origin

![Workpiece Origin](https://myminicnc.it/assets/touch-control/origin.webp)

Graphical XY origin selection with seven reference positions:

- Top left
- Top center
- Top right
- Bottom left
- Bottom center
- Bottom right
- Geometric center

Z zero is referenced to the workpiece surface.

## SmartCheck

Integrated static G-code analysis designed to help identify potential programming issues before machining.

- Supported G-code commands
- Units and positioning modes
- Geometric boundaries
- Uninterpreted command reporting

SmartCheck does not replace physical machine safety checks.

## G-code and MicroSD

- Local G-code file management
- Program analysis
- MiniCAM program storage
- Local microSD storage

## Network and CNC Management

![Network and Wi-Fi](https://myminicnc.it/assets/touch-control/network.webp)

Touchscreen-based network configuration and machine management.

- Wi-Fi network scanning
- Manual SSID configuration
- Saved network settings
- FluidNC IP address or hostname
- Configurable connection port
- Up to six CNC machine profiles
- XYZ or XYZA configuration
- Spindle, laser or hybrid operating modes

MyMiniCNC Touch Control is designed for different FluidNC-powered CNC machines, not exclusively MyMiniCNC hardware.

## Diagnostics

Integrated diagnostics interface for monitoring:

- FluidNC status
- Available sensors and signals
- Wi-Fi connection
- Touchscreen
- Memory
- MicroSD storage

## Firmware and Installation

The firmware is intended to be distributed free of charge as a precompiled binary for compatible hardware.

Installation will be possible using the official Espressif Flash Download Tool without requiring source code compilation.

## Development Status

MyMiniCNC Touch Control is an independent project currently undergoing hardware testing and functional validation.

The screenshots show the current user interface. Firmware availability will be announced on the official project website.

The touchscreen STOP function is not a substitute for a physical emergency stop system.

Community feedback and suggestions are welcome.

## Official Website and Download

**Project page:**

https://myminicnc.it/touch-control.php?lang=en

**Official website:**

https://myminicnc.it

---
## Join the MyMiniCNC Community

Join our official Discord server to follow the development of MyMiniCNC Touch Control, receive firmware updates, report bugs, request new features and share your CNC projects.

[![Join our Discord](https://img.shields.io/badge/Discord-Join%20our%20community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/A4Mjbaq4F)

**Official Discord:** https://discord.gg/A4Mjbaq4F

Developed by MyMiniCNC for the FluidNC community.
