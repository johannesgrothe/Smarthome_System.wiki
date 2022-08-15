## API Endpoints

Definition of all API endpoints of the system

Latest Api Version: 1.1.3

### Write System Config

Write a system config to the client

`
config/system/write
`

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | No                |
| Sender            | Bridge            |
| Receiver          | Client            |

#### Request

Config received by the Client

Schema: [api_client_write_system_config.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_client_write_system_config.json)

```json
{
  "config": {
    "[irrecv_pin]": "<uint>",
    "[irsend_pin]": "<uint>",
    "[mqtt_pw]": "<string>",
    "[mqtt_user]": "<string>",
    "[radio_recv_pin]": "<uint>",
    "[radio_send_pin]": "<uint>",
    "id": "<string>",
    "mqtt_ip": "<string>",
    "mqtt_port": "<uint>",
    "network_mode": "<uint>",
    "wifi_pw": "<string>",
    "wifi_ssid": "<string>"
  }
}
```

#### Response

Response acknowledging the successful writing of the Config

Schema: [default_message.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/default_message.json)

```json
{
  "ack": "<boolean>",
  "message": "<string>"
}
```

-----

### Write Event Config

Write an event config to the client

`
config/event/write
`

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | No                |
| Sender            | Bridge            |
| Receiver          | Client            |

#### Request

Config received by the Client

Schema: [api_client_write_event_config.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_client_write_event_config.json)

```json
{
  "config": {
    "events": [
      {
        "codes": [
          "<uint>"
        ],
        "event_id": "<string>"
      }
    ]
  }
}
```

#### Response

Response acknowledging the successful writing of the Config

Schema: [default_message.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/default_message.json)

```json
{
  "ack": "<boolean>",
  "message": "<string>"
}
```

-----

### Write Gadget Config

Write a gadget config to the client

`
config/gadget/write
`

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | No                |
| Sender            | Bridge            |
| Receiver          | Client            |

#### Request

Config received by the Client

Schema: [api_client_write_gadget_config.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_client_write_gadget_config.json)

```json
{
  "config": {
    "gadgets": [
      {
        "events": {
          "<[a-z0-9_]+>": [
            "<uint>"
          ]
        },
        "name": "<string>",
        "ports": {
          "<^port[0-4]$>": "<uint>"
        },
        "type": "<uint>"
      }
    ]
  }
}
```

#### Response

Response acknowledging the successful writing of the Config

Schema: [default_message.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/default_message.json)

```json
{
  "ack": "<boolean>",
  "message": "<string>"
}
```

-----

### Delete Config

Deletes all configuration files from a client

`
config/delete
`

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | No                |
| Sender            | Web Application   |
| Receiver          | Client            |

#### Request

Client ID is only needed when sent to bridge to identify client to delete config from

Schema: [api_client_delete_config.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_client_delete_config.json)

```json
{
  "id": "<string>"
}
```

#### Response

Response acknowledging the successful deleting of the config

Schema: [default_message.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/default_message.json)

```json
{
  "ack": "<boolean>",
  "message": "<string>"
}
```

-----

### Update Gadget

Updates the mutable characteristics of a gadget

`
update/gadget
`

| Option                  | Value                   |
|-------------------------|-------------------------|
| Broadcast Allowed       | Yes                     |
| Sender                  | Client, Web Application |
| Receiver                | Client                  |

#### Request

Information to update the gadget with

Schema: [api_gadget_update.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_gadget_update.json)

```json
{
  "attributes": {},
  "id": "<string>",
  "name": "<string>"
}
```

#### Response

No response is expected

-----

### System Control

Performs a system action on the Client

`
system
`

| Option                  | Value                   |
|-------------------------|-------------------------|
| Broadcast Allowed       | No                      |
| Sender                  | Bridge, Web Application |
| Receiver                | Client                  |

#### Request

The 'subject'-field needs to be set to 'reboot' to perform a reboot (currently the only option)

Schema: [client_api_system_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/client_api_system_request.json)

```json
{
  "subject": "<string>"
}
```

#### Response

Response acknowledging the successful execution of the command

Schema: [default_message.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/default_message.json)

```json
{
  "ack": "<boolean>",
  "message": "<string>"
}
```

-----

### Client Sync Request

Asks a client for sync information

`
sync
`

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | Yes               |
| Sender            | Bridge            |
| Receiver          | Client            |

#### Request

No request payload needed

Schema: [api_empty_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_empty_request.json)

```json
{}
```

#### Response

No response is expected, the client sends a separate sync broadcast afterwards

-----

### Sync Event

Syncs an event received by the bridge with other clients

`
sync/event
`

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | Yes               |
| Sender            | Bridge            |
| Receiver          | Client            |

#### Request

Event information for the Bridge

Schema: [api_event_sync_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_event_sync_request.json)

```json
{
  "event": {
    "name": "<string>",
    "timestamp": "<uint>"
  }
}
```

#### Response

No response is expected

-----

### Test Echo

Test endpoint. Responds with the same payload as the request

`
echo
`

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | Yes               |
| Sender            | Anybody           |
| Receiver          | Client            |

#### Request

Any payload. Response will mirror the payload sent.

Schema: [api_empty_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_empty_request.json)

```json
{}
```

#### Response

Response payload will be the same as the sent one

Schema: [api_any_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_any_request.json)

```json
{}
```

-----

