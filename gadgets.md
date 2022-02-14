# Gadget and Characteristic Specifications

Documentation for the gadgets and characteristics available to the system

-----

### Exported Code Libraries

| Language                                                                                                      | Link                                                                                                          |
|---------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| C++                                                                                                           | [gadget_definitions.h](https://github.com/johannesgrothe/Smarthome_System/blob/master/gadget_definitions.h)   |
| Python                                                                                                        | [gadget_definitions.py](https://github.com/johannesgrothe/Smarthome_System/blob/master/gadget_definitions.py) |
| JavaScript                                                                                                    | [gadget_definitions.js](https://github.com/johannesgrothe/Smarthome_System/blob/master/gadget_definitions.js) |

-----

## Characteristics

Characteristics Gadgets can contain

| Int Identifier    | String Identifier |
|-------------------|-------------------|
| 0                 | err_type          |
| 1                 | status            |
| 2                 | fan_speed         |
| 3                 | brightness        |
| 4                 | hue               |
| 5                 | saturation        |
| 6                 | temperature       |
| 7                 | humidity          |

### Error-Characteristic

Special Identifier for faulty characteristics. Can not legally be included in any gadget

| Parameter Name    | Parameter Value   |
|-------------------|-------------------|
| Int Identifier    | 0                 |
| String Identifier | err_type          |

-----

### Status

Basic Status (On/Off) Characteristic

| Parameter Name    | Parameter Value   |
|-------------------|-------------------|
| Int Identifier    | 1                 |
| String Identifier | status            |

-----

### Fan Speed

Fan Speed Characteristic

| Parameter Name    | Parameter Value   |
|-------------------|-------------------|
| Int Identifier    | 2                 |
| String Identifier | fan_speed         |

-----

### Brightness

Brightness Characteristic

| Parameter Name    | Parameter Value   |
|-------------------|-------------------|
| Int Identifier    | 3                 |
| String Identifier | brightness        |

-----

### Hue

Hue Characteristic (Color)

| Parameter Name    | Parameter Value   |
|-------------------|-------------------|
| Int Identifier    | 4                 |
| String Identifier | hue               |

-----

### Saturation

Saturation Characteristic (Color)

| Parameter Name    | Parameter Value   |
|-------------------|-------------------|
| Int Identifier    | 5                 |
| String Identifier | saturation        |

-----

### Temperature

Temperature Characteristic

| Parameter Name    | Parameter Value   |
|-------------------|-------------------|
| Int Identifier    | 6                 |
| String Identifier | temperature       |

-----

### Humidity

Humidity Characteristic

| Parameter Name    | Parameter Value   |
|-------------------|-------------------|
| Int Identifier    | 7                 |
| String Identifier | humidity          |

-----

## Client Gadgets

Gadgets running on the ESP Clients

| Int Identifier          | String Identifier       |
|-------------------------|-------------------------|
| 0                       | any_gadget              |
| 1                       | lamp_neopixel_rgb_basic |
| 2                       | lamp_basic              |
| 3                       | fan_westinghouse_ir     |
| 4                       | lamp_westinghouse_ir    |
| 5                       | doorbell_basic          |
| 6                       | wallswitch_basic        |
| 7                       | sensor_motion_hr501     |
| 8                       | sensor_temperature_dht  |

### Any Gadget

Special Identifier for faulty or abstract gadgets, depending on the context. It can have any combination of characteristics.

| Parameter Name    | Parameter Value   |
|-------------------|-------------------|
| Int Identifier    | 0                 |
| String Identifier | any_gadget        |
| IR Required       | False             |
| Radio Required    | False             |

#### Characteristics

This gadget does not have any characteristics attached

#### Ports

This gadget does not require any hardware port access

#### Config

This gadget does not require any additional configuration json

-----

### NeoPixel Basic RGB Lamp

AdaFruit NeoPixel controlled RGB Strips/Lamps

| Parameter Name          | Parameter Value         |
|-------------------------|-------------------------|
| Int Identifier          | 1                       |
| String Identifier       | lamp_neopixel_rgb_basic |
| IR Required             | False                   |
| Radio Required          | False                   |

#### Characteristics

- Status
- Brightness
- Hue
- Saturation

#### Ports

- 0: Port to connect the RGB Strip to

#### Config

```json
{
  "length": {
    "optional": false,
    "type": "uint"
  }
}
```

-----

### Basic Lamp

Basic Lamp that just can be turned on or off

| Parameter Name    | Parameter Value   |
|-------------------|-------------------|
| Int Identifier    | 2                 |
| String Identifier | lamp_basic        |
| IR Required       | False             |
| Radio Required    | False             |

#### Characteristics

- Status

#### Ports

- 0: Port to connect the Lamp control relais/transistor to

#### Config

This gadget does not require any additional configuration json

-----

### Westinghouse IR Fan

IR-controlled Westinghouse ceiling fan

| Parameter Name      | Parameter Value     |
|---------------------|---------------------|
| Int Identifier      | 3                   |
| String Identifier   | fan_westinghouse_ir |
| IR Required         | True                |
| Radio Required      | False               |

#### Characteristics

- Status
- Fan Speed

#### Ports

This gadget does not require any hardware port access

#### Config

This gadget does not require any additional configuration json

-----

### Westinghouse IR Fan Lamp

IR-controlled Lamp connected to a Westinghouse ceiling fan

| Parameter Name       | Parameter Value      |
|----------------------|----------------------|
| Int Identifier       | 4                    |
| String Identifier    | lamp_westinghouse_ir |
| IR Required          | True                 |
| Radio Required       | False                |

#### Characteristics

- Status

#### Ports

This gadget does not require any hardware port access

#### Config

This gadget does not require any additional configuration json

-----

### Doorbell Basic

Basic Smart Doorbell only raising an event if pressed

| Parameter Name    | Parameter Value   |
|-------------------|-------------------|
| Int Identifier    | 5                 |
| String Identifier | doorbell_basic    |
| IR Required       | False             |
| Radio Required    | False             |

#### Characteristics

This gadget does not have any characteristics attached

#### Ports

- 0: Port to connect the doorbell switch to

#### Config

This gadget does not require any additional configuration json

-----

### Basic Wallswitch

Basic Wallswitch that throws an event if pressed

| Parameter Name    | Parameter Value   |
|-------------------|-------------------|
| Int Identifier    | 6                 |
| String Identifier | wallswitch_basic  |
| IR Required       | False             |
| Radio Required    | False             |

#### Characteristics

This gadget does not have any characteristics attached

#### Ports

- 0: Port to connect the switch to

#### Config

This gadget does not require any additional configuration json

-----

### HR501 Motion Sensor

HR501 motion sensor that throws an event if triggered

| Parameter Name      | Parameter Value     |
|---------------------|---------------------|
| Int Identifier      | 7                   |
| String Identifier   | sensor_motion_hr501 |
| IR Required         | False               |
| Radio Required      | False               |

#### Characteristics

This gadget does not have any characteristics attached

#### Ports

- 0: Port to connect the HR501 motion sensor to

#### Config

This gadget does not require any additional configuration json

-----

### DHT Temperature/Humidity Sensor

DHT temperature/humidity sensor that publishes the to values as characteristic

| Parameter Name         | Parameter Value        |
|------------------------|------------------------|
| Int Identifier         | 8                      |
| String Identifier      | sensor_temperature_dht |
| IR Required            | False                  |
| Radio Required         | False                  |

#### Characteristics

- Temperature
- Humidity

#### Ports

- 0: Port to connect the DHT sensor to

#### Config

This gadget does not require any additional configuration json

-----

## Bridge Gadgets

Gadgets running on the Bridge itself (virtual Gadgets)

This platform has no gadgets specified yet.

-----

