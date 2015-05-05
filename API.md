If you have questions or find issues please feel free to contact us here: [InSTEDD Technology Users Community (Google Group)](https://groups.google.com/forum/#!forum/instedd-tech "wikilink")

## Authentication

Authentication is done using [HTTP Basic Access](http://en.wikipedia.org/wiki/Basic_access_authentication), for which you must provide a user email and password, or through the unified system for InSTEDD Platform which is handled through the GUISSO gem. 

## Connectors

### List connectors

List available connectors.

`GET /api/connectors`

* Requires authentication: yes

Example response:

```json
[
  {
    "label":"InSTEDD MBuilder",
    "guid":"d0f734f4-1d40-db5d-f784-4d0b380efbfc",
    "reflect_url":"http://hub.instedd.org/api/reflect/connectors/d0f734f4-1d40-db5d-f784-4d0b380efbfc"
  },
  {
    "label":"InSTEDD Verboice",
    "guid":"14569628-427c-dbeb-ca2e-edbb3a116ae8",
    "reflect_url":"http://hub.instedd.org/api/reflect/connectors/14569628-427c-dbeb-ca2e-edbb3a116ae8"
  }
]
```

### Reflect connector

Reflect a specific connector

`GET /api/reflect/connectors/<guid>`

* Requires authentication: yes

Parameters:

* **guid**: connector GUID

Example response:

```json
{
  "label":"InSTEDD Verboice",
  "path":"",
  "type":"entity",
  "reflect_url":"http://hub.instedd.org/api/reflect/connectors/14569628-427c-dbeb-ca2e-edbb3a116ae8",
  "properties":{
    "projects":{
      "label":"Projects",
      "type":"entity_set",
      "path":"projects",
      "reflect_url":"http://hub.instedd.org/api/reflect/connectors/14569628-427c-dbeb-ca2e-edbb3a116ae8/projects"
    }
  }
}
```

### Reflect path

Reflect a path within a connector. A path can be used to query entities related to a connector.

`GET /api/reflect/connectors/<guid>/<path>`

* Requires authentication: yes

Parameters:

* **guid**: connector GUID
* **path**: path to be queried

Example response querying Verboice applications:

```json
{
  "label":"Applications",
  "type":"entity_set",
  "path":"applications",
  "reflect_url":"http://hub.instedd.org/api/reflect/connectors/d0f734f4-1d40-db5d-f784-4d0b380efbfc/applications",
  "protocol":[
    "query"
  ],
  "entities":[
    {
      "label":"A Vervboice application",
      "path":"applications/678",
      "type":"entity",
      "reflect_url":"http://hub.instedd.org/api/reflect/connectors/d0f734f4-1d40-db5d-f784-4d0b380efbfc/applications/678"
    }
  ]
}
```

## Event Handlers (Tasks)

### List event handlers

List available event handlers.

`GET /api/event_handlers`

* Requires authentication: yes

Example response:

```json
{
  "event_handlers":[
    {
      "id":1,
      "name":"Store Phone Number",
      "enabled":true,
      "event":{
        "connector":"dc2ff9aa-2a22-6234-c0e4-34e84b64fa0f",
        "path":"projects/1/call_flows/2/$events/call_finished"
      },
      "action":{
        "connector":"7e6480e4-fcd9-798e-0b47-264db61a12f8",
        "path":"tables/1j_rNDNd7xVJbwXiTka5QJBJX6yUAghJIj92KtfO1/$actions/insert"
      },
      "binding":{
        "type":"struct",
        "members":{
          "properties":{
            "type":"struct",
            "members":{
              "phone_number":[
                "address"
              ]
            }
          }
        }
      }
    },
    {
      "id":2,
      "name":"Send SMS",
      "enabled":true,
      "event":{
        "connector":"dc2ff9aa-2a22-6234-c0e4-34e84b64fa0f",
        "path":"projects/2/call_flows/26/$events/call_finished"
      },
      "action":{
        "connector":"ce3d61a0-6ff3-4c34-cedb-03deae5da368",
        "path":"applications/1/$actions/trigger_4"
      },
      "binding":{
        "type":"struct",
        "members":{
          "sms_number":{
            "type":"literal",
            "value":"1234-6789",
          },
          "reply":[
            "vars",
            "response"
          ]
        }
      }
    }
  ]
}
```

### Create event handler

Creates a new event handler.

`POST /api/event_handlers`

* Requires authentication: yes

Parameters:

* **name**: event handler name
* **enabled**: enabled flag (true|false)
* **event**
  * **connector**: connector guid for event connector
  * **path**: connector path for event connector
* **action**
  * **connector**: connector guid for action connector
  * **path**: connector path for action connector  
* **binding**: bindings between event and action connectors

Example request:

```json
{
  "name":"Send SMS",
  "enabled":true,
  "event":{
    "connector":"dc2ff9aa-2a22-6234-c0e4-34e84b64fa0f",
    "path":"projects/2/call_flows/26/$events/call_finished"
  },
  "action":{
    "connector":"ce3d61a0-6ff3-4c34-cedb-03deae5da368",
    "path":"applications/1/$actions/trigger_4"
  },
  "binding":{
    "type":"struct",
    "members":{
      "sms_number":{
        "type":"literal",
        "value":"1234-6789",
      },
      "reply":[
        "vars",
        "response"
      ]
    }
  }
}
```

Example response:

```json
{"success":true, "id":17}
```

### Delete event handler

Deletes an existing event handler.

`DELETE /api/event_handlers/<id>`

* Requires authentication: yes

Parameters:

* **id**: id of the event handler to be deleted

Example response:

```json
{"success":true}
```