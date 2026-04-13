# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Automated testing framework for the [ESPEasy](https://github.com/letscontrolit/ESPEasy) firmware project, targeting:
- Web interface testing
- Reading and polling power monitors across various types and connection interfaces

## Architecture

- **Test Orchestrator**: Raspberry Pi 5 with POE+ NVME hat that runs automated tests (EasyTest software)
- **EasyHat**: KiCad hardware project — a custom RPi HAT containing power monitor chips and selection hardware for testing different module/bridge/monitor combinations
- **EasyTest**: Software (not yet implemented) that orchestrates test cycles across all hardware combinations

### Hardware combinations under test

- **Modules**: ESP32C3 Super Mini, ESP8266 Mini Board — inactive modules held in boot prompt by orchestrator
- **I2C bridge options**: Direct I2C or through PCA9455 bridge (with 2x INA232 + 2x PAC1711), selected via 74HC4051 analog mux (GPIO-controlled)
- **Power monitors**: INA219, INA226, INA228, INA232, PAC1711 — selected via 74HC4051 analog mux (GPIO-controlled)
- **Loading**: DAC7678 (TI, 8-channel, 12-bit, I2C) — up to 4 chips (32 channels) for VBUS (0–5V) and VSENSE (differential, -0.5V to +0.5V using channel pairs)

### Key BOM parts

- **74HC4051** — 8:1 analog mux, GPIO-controlled. Used for all I2C bus switching (bridge selection, power monitor selection). Control plane (RPi GPIO) is separate from data plane (ESP I2C).
- **DAC7678** — 8-channel 12-bit I2C DAC. Used for all analog stimulus (VBUS, VSENSE). Up to 4 on the RPi's I2C bus.
