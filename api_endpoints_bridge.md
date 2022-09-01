## API Endpoints

Definition of all API endpoints of the system

Latest Api Version: 1.1.4

### System

Endpoints for access of basic system properties and functionalities

#### Read Bridge Info

Reads information about the bridge from the bridge

`
info/bridge
`

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | Yes               |
| Sender            | Web Application   |
| Receiver          | Bridge            |
| Access Type       | Read              |
| HTTP Method       | GET               |

##### Access Levels

Access levels required to access this ressource

- [Admin](#admin)
- [User](#user)
- [Guest](#guest)

##### Request

No request payload needed

Schema: [api_empty_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_empty_request.json)

```json
{}
```

##### Response

Every bit of relevant meta information about the bridge

Schema: [api_get_info_response.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_get_info_response.json)

```json
{
  "[git_version]": "<string>",
  "[pipenv_version]": "<string>",
  "[platformio_version]": "<string>",
  "[python_version]": "<string>",
  "[software_branch]": "<string>",
  "[software_commit]": "<string>",
  "bridge_name": "<string>",
  "client_count": "<uint>",
  "connector_count": "<uint>",
  "gadget_count": "<uint>",
  "running_since": "<string>"
}
```

-----

#### Test Echo

Test endpoint. Responds with the same payload as the request

`
echo
`

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | Yes               |
| Sender            | Anybody           |
| Receiver          | Bridge            |
| Access Type       | Write             |
| HTTP Method       | POST              |

##### Access Levels

Access levels required to access this ressource

- [Admin](#admin)

##### Request

Any payload. Response will mirror the payload sent.

Schema: [api_empty_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_empty_request.json)

```json
{}
```

##### Response

Response payload will be the same as the sent one

Schema: [api_any_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_any_request.json)

```json
{}
```

-----

#### Bridge update check

Checks whether the bridge has an update available. Responds with bool value for available update and branch information

`
bridge/update/check
`

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | Yes               |
| Sender            | Web Application   |
| Receiver          | Bridge            |
| Access Type       | Read              |
| HTTP Method       | GET               |

##### Access Levels

Access levels required to access this ressource

- [Admin](#admin)

##### Request

Any payload. Response contains information about bridge.

Schema: [api_empty_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_empty_request.json)

```json
{}
```

##### Response

Response payload contains bool value for update_available and branch information (old and new, if not newest).

Schema: [api_bridge_update_check_response.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_bridge_update_check_response.json)

```json
{
  "current_date": "<string>",
  "current_version": "<string>",
  "new_date": "<string>",
  "new_version": "<string>"
}
```

-----

#### Bridge update execute

Execute update on bridge. No Response required, system reboots

`
bridge/update/execute
`

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | Yes               |
| Sender            | Web Application   |
| Receiver          | Bridge            |
| Access Type       | Write             |
| HTTP Method       | POST              |

##### Access Levels

Access levels required to access this ressource

- [Admin](#admin)

##### Request

Any payload.

Schema: [api_empty_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_empty_request.json)

```json
{}
```

##### Response

Response acknowledging the successful update of the bridge.

Schema: [default_message.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/default_message.json)

```json
{
  "ack": "<boolean>",
  "message": "<string>"
}
```

-----

#### Add user to Bridge

Adds an user to the Bridge

`
bridge/add_user
`

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | No                |
| Sender            | Web Application   |
| Receiver          | Bridge            |
| Access Type       | Write             |
| HTTP Method       | POST              |

##### Access Levels

Access levels required to access this ressource

- [Admin](#admin)

##### Request

Payload containing user credentials, access level, persistent?

Schema: [api_bridge_add_user.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_bridge_add_user.json)

```json
{
  "access_level": "<uint>",
  "password": "<string>",
  "persistent": "<boolean>",
  "username": "<string>"
}
```

##### Response

Response acknowledging the successful addition of the user

Schema: [default_message.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/default_message.json)

```json
{
  "ack": "<boolean>",
  "message": "<string>"
}
```

-----

### Gadgets

Endpoints for manipulation of gadgets running on the system

#### Read Gadgets Info

Reads information about the registered gadgets from the bridge

`
info/gadgets
`

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | Yes               |
| Sender            | Web Application   |
| Receiver          | Bridge            |
| Access Type       | Read              |
| HTTP Method       | GET               |

##### Access Levels

Access levels required to access this ressource

- [Admin](#admin)
- [User](#user)
- [Guest](#guest)

##### Request

No request payload needed

Schema: [api_empty_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_empty_request.json)

```json
{}
```

##### Response

Json containing information about all gadgets currently known to the bridge. The attributes of the individual gadgets differ between the gadget classes, see the gadget docs for detailed information.

Schema: [api_get_all_gadgets_response.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_get_all_gadgets_response.json)

```json
{
  "local": [
    {}
  ],
  "remote": [
    {
      "attributes": {},
      "class": "<uint>",
      "host_client": {
        "id": "<string>",
        "is_active": "<boolean>"
      },
      "id": "<string>",
      "is_local": "<boolean>"
    }
  ]
}
```

-----

#### Update Gadget

Updates the mutable characteristics of a gadget

`
update/gadget
`

| Option                  | Value                   |
|-------------------------|-------------------------|
| Broadcast Allowed       | Yes                     |
| Sender                  | Client, Web Application |
| Receiver                | Bridge                  |
| Access Type             | Write                   |
| HTTP Method             | POST                    |

##### Access Levels

Access levels required to access this ressource

- [Admin](#admin)
- [User](#user)
- [MQTT](#mqtt)

##### Request

Information to update the gadget with. The updatable attributes of the individual gadgets differ between the gadget classes, see the gadget docs for detailed information.

Schema: [api_gadget_update.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_gadget_update.json)

```json
{
  "attributes": {},
  "id": "<string>",
  "name": "<string>"
}
```

##### Response

No response is expected

-----

### Clients

Endpoints for the management of connected clients

#### Write Complete Config to Client

Write a complete config to a client connected to the bridge

`
config/write
`

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | No                |
| Sender            | Web Application   |
| Receiver          | Bridge            |
| Access Type       | Write             |
| HTTP Method       | POST              |

##### Access Levels

Access levels required to access this ressource

- [Admin](#admin)

##### Request

Config to write to the client

Schema: [api_empty_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_empty_request.json)

```json
{}
```

##### Response

Response acknowledging the successful writing of the Config

Schema: [default_message.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/default_message.json)

```json
{
  "ack": "<boolean>",
  "message": "<string>"
}
```

-----

#### Delete Config

Deletes all configuration files from a client

`
config/delete
`

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | No                |
| Sender            | Web Application   |
| Receiver          | Bridge            |
| Access Type       | Write             |
| HTTP Method       | POST              |

##### Access Levels

Access levels required to access this ressource

- [Admin](#admin)

##### Request

Client ID is only needed when sent to bridge to identify client to delete config from

Schema: [api_client_delete_config.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_client_delete_config.json)

```json
{
  "id": "<string>"
}
```

##### Response

Response acknowledging the successful deleting of the config

Schema: [default_message.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/default_message.json)

```json
{
  "ack": "<boolean>",
  "message": "<string>"
}
```

-----

#### Client Heartbeat

Heartbeat sent periodically by the client

`
heartbeat
`

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | Yes               |
| Sender            | Client            |
| Receiver          | Bridge            |
| Access Type       | Write             |
| HTTP Method       | POST              |

##### Access Levels

Access levels required to access this ressource

- [Admin](#admin)
- [MQTT](#mqtt)

##### Request

Config received by the Client

Schema: [bridge_heartbeat_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/bridge_heartbeat_request.json)

```json
{
  "runtime_id": "<uint>"
}
```

##### Response

No response is expected

-----

#### Read Clients Info

Reads information about the registered clients from the bridge

`
info/clients
`

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | Yes               |
| Sender            | Web Application   |
| Receiver          | Bridge            |
| Access Type       | Read              |
| HTTP Method       | GET               |

##### Access Levels

Access levels required to access this ressource

- [Admin](#admin)
- [User](#user)
- [Guest](#guest)

##### Request

No request payload needed

Schema: [api_empty_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_empty_request.json)

```json
{}
```

##### Response

Json containing information about all clients currently known to the bridge

Schema: [api_get_all_clients_response.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_get_all_clients_response.json)

```json
{
  "clients": [
    {
      "[software]": {
        "[branch]": "<string>",
        "[commit]": "<string>",
        "[uploaded]": "<string>"
      },
      "api_version": "<string>",
      "boot_mode": "<int>",
      "created": "<string>",
      "id": "<string>",
      "is_active": "<boolean>",
      "last_connected": "<string>",
      "port_mapping": {
        "<[0-9]+>": "<uint>"
      },
      "runtime_id": "<uint>"
    }
  ]
}
```

-----

#### Sync Client

Syncs a client with the bridge

`
sync/client
`

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | Yes               |
| Sender            | Client            |
| Receiver          | Bridge            |
| Access Type       | Write             |
| HTTP Method       | POST              |

##### Access Levels

Access levels required to access this ressource

- [Admin](#admin)
- [MQTT](#mqtt)

##### Request

Sync information for the client

Schema: [api_client_sync_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_client_sync_request.json)

```json
{
  "client": {
    "[software]": {
      "[branch]": "<string>",
      "[commit]": "<string>",
      "[uploaded]": "<string>"
    },
    "api_version": "<string>",
    "boot_mode": "<int>",
    "id": "<string>",
    "port_mapping": {
      "<[0-9]+>": "<uint>"
    },
    "runtime_id": "<uint>"
  },
  "gadgets": [
    {
      "attributes": {},
      "id": "<string>",
      "type": "<uint>"
    }
  ]
}
```

##### Response

No response is expected

-----

#### Reboot Client

Reboots a client

`
reboot/client
`

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | No                |
| Sender            | Web Application   |
| Receiver          | Bridge            |
| Access Type       | Write             |
| HTTP Method       | POST              |

##### Access Levels

Access levels required to access this ressource

- [Admin](#admin)
- [User](#user)

##### Request

Client ID is only needed when sent to bridge to identify client to reboot from

Schema: [api_client_reboot_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_client_reboot_request.json)

```json
{
  "id": "<string>"
}
```

##### Response

Response acknowledging the successful initialization of the reboot

Schema: [default_message.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/default_message.json)

```json
{
  "ack": "<boolean>",
  "message": "<string>"
}
```

-----

### Gadget Publishers

Endpoints for the management of gadget publishers exposing gadgets on this system

#### Read Gadget Publisher Info

Reads information about the active gadget publishers from the bridge

`
info/gadget_publishers
`

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | Yes               |
| Sender            | Web Application   |
| Receiver          | Bridge            |
| Access Type       | Read              |
| HTTP Method       | GET               |

##### Access Levels

Access levels required to access this ressource

- [Admin](#admin)
- [User](#user)

##### Request

No request payload needed

Schema: [api_empty_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_empty_request.json)

```json
{}
```

##### Response

Json containing information about all gadget publishers currently running on the bridge

Schema: [api_get_all_gadget_publishers.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_get_all_gadget_publishers.json)

```json
{
  "gadget_publishers": [
    {
      "type": "<string>"
    }
  ]
}
```

-----

### Config Management

Endpoints for accessing the integrated client config storage

#### Retrieve all stored configs

Retrieve all stored Configs, currently stored on the Bridge

`
config/storage/get_all
`

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | No                |
| Sender            | Web Application   |
| Receiver          | Bridge            |
| Access Type       | Read              |
| HTTP Method       | GET               |

##### Access Levels

Access levels required to access this ressource

- [Admin](#admin)
- [User](#user)

##### Request

No data required for request

Schema: [api_empty_request.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_empty_request.json)

```json
{}
```

##### Response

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

#### Retrieve stored config

Retrieve the requested config, from the Bridge

`
config/storage/get
`

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | No                |
| Sender            | Web Application   |
| Receiver          | Bridge            |
| Access Type       | Read              |
| HTTP Method       | GET               |

##### Access Levels

Access levels required to access this ressource

- [Admin](#admin)
- [User](#user)

##### Request

Name of the config to be retrieved

Schema: [api_config_delete_get.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_config_delete_get.json)

```json
{
  "name": "<string>"
}
```

##### Response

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
}
```

-----

#### Save config

Save a config, received via request, on the Bridge

`
config/storage/save
`

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | No                |
| Sender            | Web Application   |
| Receiver          | Bridge            |
| Access Type       | Write             |
| HTTP Method       | POST              |

##### Access Levels

Access levels required to access this ressource

- [Admin](#admin)

##### Request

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
      "irrecv_pin": "<uint>",
      "irsend_pin": "<uint>",
      "mqtt_ip": "<string>",
      "mqtt_port": "<uint>",
      "mqtt_pw": "<string>",
      "mqtt_user": "<string>",
      "network_mode": "<uint>",
      "radio_recv_pin": "<uint>",
      "radio_send_pin": "<uint>",
      "wifi_pw": "<string>",
      "wifi_ssid": "<string>"
    }
  },
  "overwrite": "<boolean>"
}
```

##### Response

Response acknowledging the successful saving of the config

Schema: [default_message.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/default_message.json)

```json
{
  "ack": "<boolean>",
  "message": "<string>"
}
```

-----

#### Delete Config

Deletes a config from the Bridge

`
config/storage/delete
`

| Option            | Value             |
|-------------------|-------------------|
| Broadcast Allowed | No                |
| Sender            | Web Application   |
| Receiver          | Bridge            |
| Access Type       | Write             |
| HTTP Method       | POST              |

##### Access Levels

Access levels required to access this ressource

- [Admin](#admin)

##### Request

Name, of config to be deleted, received by the Bridge

Schema: [api_config_delete_get.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/api_config_delete_get.json)

```json
{
  "name": "<string>"
}
```

##### Response

Response acknowledging the successful deletion of the config

Schema: [default_message.json](https://github.com/johannesgrothe/Smarthome_System/blob/master/json_schemas/default_message.json)

```json
{
  "ack": "<boolean>",
  "message": "<string>"
}
```

-----

