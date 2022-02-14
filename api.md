# Smarthome API Specification

Documentation for the smarthome systems API endpoints

Latest Api Version: 1.0.6

-----

### Exported Code Libraries

| Language                                                                                                | Link                                                                                                    |
|---------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| C++                                                                                                     | [api_definitions.h](https://github.com/johannesgrothe/Smarthome_System/blob/master/api_definitions.h)   |
| Python                                                                                                  | [api_definitions.py](https://github.com/johannesgrothe/Smarthome_System/blob/master/api_definitions.py) |
| JavaScript                                                                                              | [api_definitions.js](https://github.com/johannesgrothe/Smarthome_System/blob/master/api_definitions.js) |

-----

## Bridge

### Write Complete Config to Client

Write a complete config to a client connected to the bridge

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | No                |
| Sender            | Web Application   |
| Receiver          | Bridge            |
| HTTP Method       | POST              |

`
config/write
`

#### Request

Config to write to the client

Schema: [api_client_write_config.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_client_write_config.json)

```json
{
  "config": {
    "description": "<string>",
    "events": {
      "events": [
        {
          "codes": [
            "<uint>"
          ],
          "event_id": "<string>"
        }
      ]
    },
    "gadgets": {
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
    },
    "name": "<string>",
    "system": {
      "id": "<string>",
      "irrecv_pin": "Optional<uint>",
      "irsend_pin": "Optional<uint>",
      "mqtt_ip": "<string>",
      "mqtt_port": "<uint>",
      "mqtt_pw": "Optional<string>",
      "mqtt_user": "Optional<string>",
      "network_mode": "<uint>",
      "radio_recv_pin": "Optional<uint>",
      "radio_send_pin": "Optional<uint>",
      "wifi_pw": "<string>",
      "wifi_ssid": "<string>"
    }
  }
}
```

#### Response

Response acknowledging the successful writing of the Config

Schema: [default_message.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/default_message.json)

```json
{
  "ack": "<boolean>",
  "status": "<string>"
}
```

-----

### Delete Config

Deletes all configuration files from a client

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | No                |
| Sender            | Web Application   |
| Receiver          | Bridge            |
| HTTP Method       | POST              |

`
config/delete
`

#### Request

Client ID is only needed when sent to bridge to identify client to delete config from

Schema: [api_client_delete_config.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_client_delete_config.json)

```json
{
  "client_id": "Optional<string>"
}
```

#### Response

Response acknowledging the successful deleting of the config

Schema: [default_message.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/default_message.json)

```json
{
  "ack": "<boolean>",
  "status": "<string>"
}
```

-----

### Client Heartbeat

Heartbeat sent periodically by the client

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | Yes               |
| Sender            | Client            |
| Receiver          | Bridge            |
| HTTP Method       | No HTTP Allowed   |

`
heartbeat
`

#### Request

Config received by the Client

Schema: [bridge_heartbeat_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/bridge_heartbeat_request.json)

```json
{
  "runtime_id": "<uint>"
}
```

#### Response

No response is expected

-----

### Read Bridge Info

Reads information about the bridge from the bridge

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | Yes               |
| Sender            | Web Application   |
| Receiver          | Bridge            |
| HTTP Method       | GET               |

`
info/bridge
`

#### Request

No request payload needed

Schema: [api_empty_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_empty_request.json)

```json
{}
```

#### Response

Every bit of relevant meta information about the bridge

Schema: [api_get_info_response.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_get_info_response.json)

```json
{
  "bridge_name": "<string>",
  "client_count": "<uint>",
  "connector_count": "<uint>",
  "gadget_count": "<uint>",
  "git_version": "Optional<string>",
  "pipenv_version": "Optional<string>",
  "platformio_version": "Optional<string>",
  "python_version": "Optional<string>",
  "running_since": "<string>",
  "software_branch": "Optional<string>",
  "software_commit": "Optional<string>"
}
```

-----

### Read Clients Info

Reads information about the registered clients from the bridge

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | Yes               |
| Sender            | Web Application   |
| Receiver          | Bridge            |
| HTTP Method       | GET               |

`
info/clients
`

#### Request

No request payload needed

Schema: [api_empty_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_empty_request.json)

```json
{}
```

#### Response

Json containing information about all clients currently known to the bridge

Schema: [api_get_all_clients_response.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_get_all_clients_response.json)

```json
{
  "clients": [
    {
      "api_version": "<string>",
      "boot_mode": "<int>",
      "port_mapping": {
        "<[0-9]+>": "<uint>"
      },
      "runtime_id": "<uint>",
      "sw_branch": "Optional<string>",
      "sw_commit": "Optional<string>",
      "sw_uploaded": "Optional<string>"
    }
  ]
}
```

-----

### Read Gadgets Info

Reads information about the registered gadgets from the bridge

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | Yes               |
| Sender            | Web Application   |
| Receiver          | Bridge            |
| HTTP Method       | GET               |

`
info/gadgets
`

#### Request

No request payload needed

Schema: [api_empty_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_empty_request.json)

```json
{}
```

#### Response

Json containing information about all gadgets currently known to the bridge

Schema: [api_get_all_gadgets_response.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_get_all_gadgets_response.json)

```json
{
  "gadgets": [
    {
      "characteristics": [
        {
          "max": "<int>",
          "min": "<int>",
          "percentage_value": "<uint>",
          "step_value": "<uint>",
          "steps": "<uint>",
          "true_value": "<int>",
          "type": "<uint>"
        }
      ],
      "client": "<string>",
      "id": "<string>",
      "type": "<uint>"
    }
  ]
}
```

-----

### Update Gadget

Updates the mutable characteristics of a gadget

| Option                  | Value                   |
|-------------------------|-------------------------|
| Broadcast Allowed       | Yes                     |
| Sender                  | Client, Web Application |
| Receiver                | Bridge                  |
| HTTP Method             | POST                    |

`
update/gadget
`

#### Request

Information to update the gadget with

Schema: [api_gadget_update_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_gadget_update_request.json)

```json
{
  "characteristics": [
    {
      "step_value": "<int>",
      "type": "<uint>"
    }
  ],
  "id": "<string>",
  "name": "<string>"
}
```

#### Response

No response is expected

-----

### Sync Client

Syncs a client with the bridge

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | Yes               |
| Sender            | Client            |
| Receiver          | Bridge            |
| HTTP Method       | No HTTP Allowed   |

`
sync/client
`

#### Request

Sync information for the client

Schema: [api_client_sync_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_client_sync_request.json)

```json
{
  "client": {
    "api_version": "<string>",
    "boot_mode": "<int>",
    "port_mapping": {
      "<[0-9]+>": "<uint>"
    },
    "runtime_id": "<uint>",
    "sw_branch": "Optional<string>",
    "sw_commit": "Optional<string>",
    "sw_uploaded": "Optional<string>"
  },
  "gadgets": [
    {
      "characteristics": [
        {
          "max": "<int>",
          "min": "<int>",
          "percentage_value": "<uint>",
          "step_value": "<uint>",
          "steps": "<uint>",
          "true_value": "<int>",
          "type": "<uint>"
        }
      ],
      "client": "<string>",
      "id": "<string>",
      "type": "<uint>"
    }
  ]
}
```

#### Response

No response is expected

-----

### Reboot Client

Reboots a client

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | No                |
| Sender            | Web Application   |
| Receiver          | Bridge            |
| HTTP Method       | POST              |

`
reboot/client
`

#### Request

Client ID is only needed when sent to bridge to identify client to reboot from

Schema: [api_client_delete_config.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_client_delete_config.json)

```json
{
  "client_id": "Optional<string>"
}
```

#### Response

Response acknowledging the successful initialization of the reboot

Schema: [default_message.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/default_message.json)

```json
{
  "ack": "<boolean>",
  "status": "<string>"
}
```

-----

### Sync Event

Syncs an Event created on the Client with the Bridge

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | Yes               |
| Sender            | Client            |
| Receiver          | Bridge            |
| HTTP Method       | No HTTP Allowed   |

`
sync/event
`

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

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | Yes               |
| Sender            | Anybody           |
| Receiver          | Bridge            |
| HTTP Method       | No HTTP Allowed   |

`
echo
`

#### Request

Any payload. Response will mirror the payload sent.

Schema: [api_empty_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_empty_request.json)

```json
{}
```

#### Response

Response payload will be the same as the sent one

-----

### Retrieve all stored configs

Retrieve all stored Configs, currently stored on the Bridge

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | No                |
| Sender            | Web Application   |
| Receiver          | Bridge            |
| HTTP Method       | GET               |

`
config/storage/get_all
`

#### Request

No data required for request

Schema: [api_empty_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_empty_request.json)

```json
{}
```

#### Response

Response that contains the names and descriptions of all configs

Schema: [api_config_get_all_response.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_config_get_all_response.json)

```json
{
  "configs": {
    "<^[a-zA-Z_0-9]+$>": "<string>"
  }
}
```

-----

### Retrieve stored config

Retrieve the requested config, from the Bridge

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | No                |
| Sender            | Web Application   |
| Receiver          | Bridge            |
| HTTP Method       | GET               |

`
config/storage/get
`

#### Request

Name of the config to be retrieved

Schema: [api_config_delete_get.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_config_delete_get.json)

```json
{
  "name": "<string>"
}
```

#### Response

Response that contains the requested config

Schema: [api_config_get_response.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_config_get_response.json)

```json
{
  "config": {
    "description": "<string>",
    "events": {
      "events": [
        {
          "codes": [
            "<uint>"
          ],
          "event_id": "<string>"
        }
      ]
    },
    "gadgets": {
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
    },
    "name": "<string>",
    "system": {
      "id": "<string>",
      "irrecv_pin": "Optional<uint>",
      "irsend_pin": "Optional<uint>",
      "mqtt_ip": "<string>",
      "mqtt_port": "<uint>",
      "mqtt_pw": "Optional<string>",
      "mqtt_user": "Optional<string>",
      "network_mode": "<uint>",
      "radio_recv_pin": "Optional<uint>",
      "radio_send_pin": "Optional<uint>",
      "wifi_pw": "<string>",
      "wifi_ssid": "<string>"
    }
  }
}
```

-----

### Save config

Save a config, received via request, on the Bridge

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | No                |
| Sender            | Web Application   |
| Receiver          | Bridge            |
| HTTP Method       | POST              |

`
config/storage/save
`

#### Request

Config received by the Bridge

Schema: [api_config_save.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_config_save.json)

```json
{
  "config": {
    "description": "<string>",
    "events": {
      "events": [
        {
          "codes": [
            "<uint>"
          ],
          "event_id": "<string>"
        }
      ]
    },
    "gadgets": {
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
    },
    "name": "<string>",
    "system": {
      "id": "<string>",
      "irrecv_pin": "Optional<uint>",
      "irsend_pin": "Optional<uint>",
      "mqtt_ip": "<string>",
      "mqtt_port": "<uint>",
      "mqtt_pw": "Optional<string>",
      "mqtt_user": "Optional<string>",
      "network_mode": "<uint>",
      "radio_recv_pin": "Optional<uint>",
      "radio_send_pin": "Optional<uint>",
      "wifi_pw": "<string>",
      "wifi_ssid": "<string>"
    }
  },
  "overwrite": "<boolean>"
}
```

#### Response

Response acknowledging the successful saving of the config

Schema: [default_message.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/default_message.json)

```json
{
  "ack": "<boolean>",
  "status": "<string>"
}
```

-----

### Delete Config

Deletes a config from the Bridge

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | No                |
| Sender            | Web Application   |
| Receiver          | Bridge            |
| HTTP Method       | POST              |

`
config/storage/delete
`

#### Request

Name, of config to be deleted, received by the Bridge

Schema: [api_config_delete_get.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_config_delete_get.json)

```json
{
  "name": "<string>"
}
```

#### Response

Response acknowledging the successful deletion of the config

Schema: [default_message.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/default_message.json)

```json
{
  "ack": "<boolean>",
  "status": "<string>"
}
```

-----

### Bridge update check

Checks whether the bridge has an update available. Responds with bool value for available update and branch information

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | Yes               |
| Sender            | Web Application   |
| Receiver          | Bridge            |
| HTTP Method       | GET               |

`
bridge/update/check
`

#### Request

Any payload. Response contains information about bridge.

Schema: [api_empty_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_empty_request.json)

```json
{}
```

#### Response

Response payload contains bool value for update_available and branch information (old and new, if not newest).

Schema: [api_bridge_update_check_response.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_bridge_update_check_response.json)

```json
{
  "current_branch_name": "<string>",
  "current_branch_release_date": "<string>",
  "current_commit_hash": "<string>",
  "new_branch_name": "<string>",
  "new_branch_release_date": "<string>",
  "new_commit_hash": "<string>",
  "num_commits_between_branches": "<uint>",
  "update_available": "<boolean>"
}
```

-----

### Bridge update execute

Execute update on bridge. No Response required, system reboots

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | Yes               |
| Sender            | Web Application   |
| Receiver          | Bridge            |
| HTTP Method       | POST              |

`
bridge/update/execute
`

#### Request

Any payload.

Schema: [api_empty_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_empty_request.json)

```json
{}
```

#### Response

Response acknowledging the successful update of the bridge.

Schema: [default_message.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/default_message.json)

```json
{
  "ack": "<boolean>",
  "status": "<string>"
}
```

-----

## Client

### Write System Config

Write a system config to the client

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | No                |
| Sender            | Bridge            |
| Receiver          | Client            |

`
config/system/write
`

#### Request

Config received by the Client

Schema: [api_client_write_system_config.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_client_write_system_config.json)

```json
{
  "config": {
    "id": "<string>",
    "irrecv_pin": "Optional<uint>",
    "irsend_pin": "Optional<uint>",
    "mqtt_ip": "<string>",
    "mqtt_port": "<uint>",
    "mqtt_pw": "Optional<string>",
    "mqtt_user": "Optional<string>",
    "network_mode": "<uint>",
    "radio_recv_pin": "Optional<uint>",
    "radio_send_pin": "Optional<uint>",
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
  "status": "<string>"
}
```

-----

### Write Event Config

Write an event config to the client

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | No                |
| Sender            | Bridge            |
| Receiver          | Client            |

`
config/event/write
`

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
  "status": "<string>"
}
```

-----

### Write Gadget Config

Write a gadget config to the client

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | No                |
| Sender            | Bridge            |
| Receiver          | Client            |

`
config/gadget/write
`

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
  "status": "<string>"
}
```

-----

### Delete Config

Deletes all configuration files from a client

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | No                |
| Sender            | Web Application   |
| Receiver          | Client            |

`
config/delete
`

#### Request

Client ID is only needed when sent to bridge to identify client to delete config from

Schema: [api_client_delete_config.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_client_delete_config.json)

```json
{
  "client_id": "Optional<string>"
}
```

#### Response

Response acknowledging the successful deleting of the config

Schema: [default_message.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/default_message.json)

```json
{
  "ack": "<boolean>",
  "status": "<string>"
}
```

-----

### Update Gadget

Updates the mutable characteristics of a gadget

| Option                  | Value                   |
|-------------------------|-------------------------|
| Broadcast Allowed       | Yes                     |
| Sender                  | Client, Web Application |
| Receiver                | Client                  |

`
update/gadget
`

#### Request

Information to update the gadget with

Schema: [api_gadget_update_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_gadget_update_request.json)

```json
{
  "characteristics": [
    {
      "step_value": "<int>",
      "type": "<uint>"
    }
  ],
  "id": "<string>",
  "name": "<string>"
}
```

#### Response

No response is expected

-----

### Reboot Client

Reboots a client

| Option                  | Value                   |
|-------------------------|-------------------------|
| Broadcast Allowed       | No                      |
| Sender                  | Bridge, Web Application |
| Receiver                | Client                  |

`
reboot/client
`

#### Request

Client ID is only needed when sent to bridge to identify client to reboot from

Schema: [api_client_delete_config.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_client_delete_config.json)

```json
{
  "client_id": "Optional<string>"
}
```

#### Response

Response acknowledging the successful initialization of the reboot

Schema: [default_message.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/default_message.json)

```json
{
  "ack": "<boolean>",
  "status": "<string>"
}
```

-----

### Client Sync Request

Asks a client for sync information

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | Yes               |
| Sender            | Bridge            |
| Receiver          | Client            |

`
sync
`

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

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | Yes               |
| Sender            | Bridge            |
| Receiver          | Client            |

`
sync/event
`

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

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | Yes               |
| Sender            | Anybody           |
| Receiver          | Client            |

`
echo
`

#### Request

Any payload. Response will mirror the payload sent.

Schema: [api_empty_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_empty_request.json)

```json
{}
```

#### Response

Response payload will be the same as the sent one

-----

