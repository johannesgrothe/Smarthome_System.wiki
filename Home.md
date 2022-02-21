# Welcome to the Smarthome Wiki

This wiki will be the same on every repository that has to do with this project.

There are so far:

- [Client](https://github.com/johannesgrothe/Smarthome_ESP32): Client software running on an ESP Microcontroller
- [Bridge](https://github.com/johannesgrothe/Smarthome_Bridge): Bridge software
- [Webinterface](https://github.com/johannesgrothe/Smarthome_Webinterface): React webinterface for bridge control
- [System](https://github.com/johannesgrothe/Smarthome_System): Smarthome System specification
- [Infrastructure](https://github.com/johannesgrothe/Smarthome_Infrastructure): Docker (-compose) project to deploy
  bridge, mqtt broker and webinterface

_____

## System

### Protocol

Definition for the Protocol used to send Information between the Bridge and the Clients/ESP32s.
[protocol.md](Protocol)

### API

API Specification of the Client and Bridge
[api.md](api)

_____

## Clients

The clients are microcontrollers running the [Client Software](https://github.com/johannesgrothe/Smarthome_ESP32),
syncing their gadgets to [Bridges](#bridge) connected to the same MQTT broker. They are not reliant on Wi-Fi though, but
can also be controlled via IR commands if configured.

### EEPROM Layout

Layout of the EEPROM
[eeprom_layout.md](EEPROM_Layout)

### Gadget Types

Definition of the different Gadgets available to the clients
[gadgets.md](Gadgets)

_____

## Bridge

The bridge runs the [Bridge Software](https://github.com/johannesgrothe/Smarthome_Bridge) and collects information about
all clients connected to the same MQTT broker. The bridge itself and all connected clients with their gadgets can be
controlled either using the Console Toolkit inside the bridge repository or using
the [Webinterface](https://github.com/johannesgrothe/Smarthome_Webinterface).