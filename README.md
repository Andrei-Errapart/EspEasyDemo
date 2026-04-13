# Introduction

This project is about automated testing of the ESPEasy project, especially of the following functions:
1) Web interface
2) Reading and polling power monitors of various types and connection interfaces.

# Test orchestrator

Test orchestrator is an RPI5 featuring the following:
- POE+ NVME hat. POE+ for the power supply, NVME for the speed and reliability of operation
- EasyHat is a HAT containg the power monitor chips and associated hardware permitting testing of various combinations
- EasyTest software running the automated tests on invocation

In practice, one might want to run EasyTest through and Github workflow/action.

# EasyHat
Kicad project for the purpose of testing the ESPEasy firmware by running it in many different combinations of modules, I2C bridge on/off and power monitors 

The orchestrator RPI5 controls the selection of options.

## Module options
- ESP32C3 Super Mini
- ESP8266 Mini Board (FT232 ESP8266MOD 4Mbit flash)

Selection of module option is implemented by having the inactive modules stuck in boot prompt by the orchestrator.
The modules themselves are permanently 

## Bridge options
- Direct I2C connection
- Through PCA9455 I2C bridge, which has 2x INA232 and 2x PAC1711 permanently connected

Selection of bridge option is done with an I2C switch 74HC4051.


## Power monitor options
- INA219 break-out board
- INA226 break-out board
- INA228 break-out board
- INA232 chip
- PAC1711 chip

Selection of a power monitor option is done with an I2C switch 74HC4051.

## Power monitor loading
DAC7678 (TI, 8-channel, 12-bit, I2C) is used for all analog stimulus generation. Up to 4 DAC7678 chips (32 channels total) are available on the RPi's I2C bus.

1) VBUS DAC channels feed the VBUS inputs of the power monitors with up to 5V.
2) VSENSE DAC channels feed the VSENSE+/VSENSE- with differential signal in the range -0.5V ... +0.5V, using two channels per differential pair biased around a midpoint.

## EasyTest
This is the software orchestrating the tests. This cycles all the combinations through, each time testing

