# Client Gadgets

Gadgets running on the ESP clients (remote gadgets)

| Int Identifier          | String Identifier       |
|-------------------------|-------------------------|
| 0                       | lamp_neopixel_rgb_basic |
| 1                       | lamp_basic              |
| 2                       | fan_westinghouse_ir     |
| 3                       | lamp_westinghouse_ir    |
| 4                       | doorbell_basic          |
| 5                       | wallswitch_basic        |
| 6                       | sensor_motion_hr501     |
| 7                       | sensor_temperature_dht  |

## NeoPixel Basic RGB Lamp

AdaFruit NeoPixel controlled RGB Strips/Lamps

| Parameter Name          | Parameter Value         |
|-------------------------|-------------------------|
| Int Identifier          | 0                       |
| String Identifier       | lamp_neopixel_rgb_basic |
| IR Required             | False                   |
| Radio Required          | False                   |

### Ports

- 0: Port to connect the RGB Strip to

### Config

```json
{
  "length": {
    "optional": false,
    "type": "uint"
  }
}
```

-----

## Basic Lamp

Basic Lamp that just can be turned on or off

| Parameter Name    | Parameter Value   |
|-------------------|-------------------|
| Int Identifier    | 1                 |
| String Identifier | lamp_basic        |
| IR Required       | False             |
| Radio Required    | False             |

### Ports

- 0: Port to connect the Lamp control relais/transistor to

### Config

This gadget does not require any additional configuration json

-----

## Westinghouse IR Fan

IR-controlled Westinghouse ceiling fan

| Parameter Name      | Parameter Value     |
|---------------------|---------------------|
| Int Identifier      | 2                   |
| String Identifier   | fan_westinghouse_ir |
| IR Required         | True                |
| Radio Required      | False               |

### Ports

This gadget does not require any hardware port access

### Config

This gadget does not require any additional configuration json

-----

## Westinghouse IR Fan Lamp

IR-controlled Lamp connected to a Westinghouse ceiling fan

| Parameter Name       | Parameter Value      |
|----------------------|----------------------|
| Int Identifier       | 3                    |
| String Identifier    | lamp_westinghouse_ir |
| IR Required          | True                 |
| Radio Required       | False                |

### Ports

This gadget does not require any hardware port access

### Config

This gadget does not require any additional configuration json

-----

## Doorbell Basic

Basic Smart Doorbell only raising an event if pressed

| Parameter Name    | Parameter Value   |
|-------------------|-------------------|
| Int Identifier    | 4                 |
| String Identifier | doorbell_basic    |
| IR Required       | False             |
| Radio Required    | False             |

### Ports

- 0: Port to connect the doorbell switch to

### Config

This gadget does not require any additional configuration json

-----

## Basic Wallswitch

Basic Wallswitch that throws an event if pressed

| Parameter Name    | Parameter Value   |
|-------------------|-------------------|
| Int Identifier    | 5                 |
| String Identifier | wallswitch_basic  |
| IR Required       | False             |
| Radio Required    | False             |

### Ports

- 0: Port to connect the switch to

### Config

This gadget does not require any additional configuration json

-----

## HR501 Motion Sensor

HR501 motion sensor that throws an event if triggered

| Parameter Name      | Parameter Value     |
|---------------------|---------------------|
| Int Identifier      | 6                   |
| String Identifier   | sensor_motion_hr501 |
| IR Required         | False               |
| Radio Required      | False               |

### Ports

- 0: Port to connect the HR501 motion sensor to

### Config

This gadget does not require any additional configuration json

-----

## DHT Temperature/Humidity Sensor

DHT temperature/humidity sensor that publishes the to values as characteristic

| Parameter Name         | Parameter Value        |
|------------------------|------------------------|
| Int Identifier         | 7                      |
| String Identifier      | sensor_temperature_dht |
| IR Required            | False                  |
| Radio Required         | False                  |

### Ports

- 0: Port to connect the DHT sensor to

### Config

This gadget does not require any additional configuration json

-----

