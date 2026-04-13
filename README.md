# Test orchestrator

Test orchestrator is an RPI5 running off from an NVME, for the purpose of speed.

# EasyHat
Kicad project for the purpose of testing the ESPEasy firmware by running it in many different combinations of modules, I2C bridge on/off and power monitors 

## Module options
- ESP32C3 Super Mini
- ESP8266 Mini Board (FT232 ESP8266MOD 4Mbit flash)

Selection of module option is implemented by having the inactive modules stuck in boot prompt by the orchestrator.

## Bridge options
- Direct I2C connection
- Through PCA9455 I2C bridge, which has 2x INA232 and 2x PAC1711 permanently connected, each to different voltage and load.

Selection of bridge option is done with an I2C switch
TBD: switch type (could be analog switch)

## Power monitor options
- INA219 break-out board
- INA226 break-out board
- INA228 break-out board
- INA232 chip
- PAC1711 chip

Selection of a power monitor option is done with an I2C switch.
TBD: switch type (could be analog switch)
