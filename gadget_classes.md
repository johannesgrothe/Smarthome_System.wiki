# Gadget Classes

General categories of gadgets. Two gadgets of the same class have the same attributes but may differ in implemetation

## Lamp

Normal On/Off Lamp

| Parameter Name  | Parameter Value |
|-----------------|-----------------|
| Int Identifier  | 0               |

### Gadget Properties

No information available

### Updatable Properties

No information available

-----

## Adjustable Lamp

Brightness-Adjustable Lamp

| Parameter Name  | Parameter Value |
|-----------------|-----------------|
| Int Identifier  | 1               |

### Gadget Properties

No information available

### Updatable Properties

No information available

-----

## RGB Lamp

Fully RGB-Controllable Lightsource

| Parameter Name  | Parameter Value |
|-----------------|-----------------|
| Int Identifier  | 2               |

### Gadget Properties

All properties of this Gadget

```json
{
  "blue": "<uint>",
  "green": "<uint>",
  "red": "<uint>"
}
```

### Updatable Properties

All properties that can be updated

```json
{
  "blue": "<uint>",
  "green": "<uint>",
  "red": "<uint>"
}
```

-----

## Fan

Any kind of Fan

| Parameter Name  | Parameter Value |
|-----------------|-----------------|
| Int Identifier  | 3               |

### Gadget Properties

All properties of this Gadget

```json
{
  "speed": "<uint>",
  "steps": "<uint>"
}
```

### Updatable Properties

All properties that can be updated

```json
{
  "speed": "<uint>"
}
```

-----

## TV

A Television. You know, the shiny noisy thing

| Parameter Name  | Parameter Value |
|-----------------|-----------------|
| Int Identifier  | 4               |

### Gadget Properties

All properties of this Gadget

```json
{
  "source": "<string>",
  "sources": [
    "<string>"
  ],
  "status": "<boolean>"
}
```

### Updatable Properties

All properties that can be updated

```json
{
  "source": "<string>",
  "status": "<boolean>"
}
```

-----

## Media Player

Any kind of media player/game console

| Parameter Name  | Parameter Value |
|-----------------|-----------------|
| Int Identifier  | 5               |

### Gadget Properties

No information available

### Updatable Properties

No information available

-----

## Humidity Sensor

Humidity Sensor

| Parameter Name  | Parameter Value |
|-----------------|-----------------|
| Int Identifier  | 6               |

### Gadget Properties

No information available

### Updatable Properties

No information available

-----

## Temperature Sensor

Temperature Sensor

| Parameter Name  | Parameter Value |
|-----------------|-----------------|
| Int Identifier  | 7               |

### Gadget Properties

No information available

### Updatable Properties

No information available

-----

## Humidity + Temperature Sensor

Humidity + Temperature Sensor

| Parameter Name  | Parameter Value |
|-----------------|-----------------|
| Int Identifier  | 8               |

### Gadget Properties

No information available

### Updatable Properties

No information available

-----

## Movement Sensor

Movement Sensor

| Parameter Name  | Parameter Value |
|-----------------|-----------------|
| Int Identifier  | 9               |

### Gadget Properties

No information available

### Updatable Properties

No information available

-----

## Doorbell

A basic door bell

| Parameter Name  | Parameter Value |
|-----------------|-----------------|
| Int Identifier  | 10              |

### Gadget Properties

No information available

### Updatable Properties

No information available

-----

## Stateless Switch

A trigger-switch without a state

| Parameter Name  | Parameter Value |
|-----------------|-----------------|
| Int Identifier  | 11              |

### Gadget Properties

No information available

### Updatable Properties

No information available

-----

## Switch

A basic switch that can be on or off

| Parameter Name  | Parameter Value |
|-----------------|-----------------|
| Int Identifier  | 12              |

### Gadget Properties

No information available

### Updatable Properties

No information available

-----

