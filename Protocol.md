Overview
The follow documentation describes the request-response JSON protocol used by UI Sleuth's design server.
The protocol and workflow engine are implemented in C#. The solution is `Mobile/uisleuth.sln`.

## Protocol

All requests and responses inherit from the `UIMessage` abstract type.

#### UIMessage
* **time** (optional) The time the message was created, not sent.
* **action** (required) The message's type. Similar to a function name.
* **messageId** (optional) a unique identifier for a particular message instance.
* **nextSuggestedMessage** (optional) suggest the next message that should sent by the client.
---

#### Request & Response

All design server responses inherit from the `Response` abstract type.

**Response**
* **unhandledExceptionOccurred** true|false;
* **exceptionMessage** (optional) description of error.

All client requests inherit from the `Request` abstract type. It has no properties of its own.

---

#### GetVisualTreeRequest

Retrieve the current page's visual element graph. Typically the first request after the connection handshake has completed. This request may be sent multiple times per execution.

```json
{"action": "GetVisualTreeRequest"}
```
---

#### GetVisualTreeResponse

The design server's response to `GetVisualTreeRequest`.
* **root** (`UIWidget`) A `Xamarin.Forms.Page` instance.
    * **id** (`Guid`)
    * **type**
    * **fullTypeName**
    * **name**
    * **isDataBound**
    * **canDelete**
    * **isLayout**
    * **isCell**
    * **allowsManyChildren**
    * **hasContentProperty**
    * **isContentPropertyViewType**
    * **contentPropertyTypeName**
    * **dimensions**
    * **children**
    * **properties**
    * **attachedProperties**
    * **events**
    
```json
{
   "root":{
      "id":"023b1a9b-13b9-42aa-8489-69b3e0292a04",
      "type":"MainPage",
      "fullTypeName":"App1.MainPage",
      "name":null,
      "isDatabound":false,
      "canDelete":false,
      "isLayout":true,
      "isCell":false,
      "allowsManyChildren":false,
      "hasContentProperty":false,
      "isContentPropertyViewType":false,
      "contentPropertyTypeName":null,
      "dimensions":{
         "x":0,
         "y":23.9,
         "width":447.4,
         "height":723.3
      },
      "children":[
         {
            "id":"3f1d278c-e6cf-4e74-8f62-5818dd560f46",
            "type":"Label",
            "fullTypeName":"Xamarin.Forms.Label",
            "name":"Unknown",
            "isDatabound":false,
            "canDelete":true,
            "isLayout":false,
            "isCell":false,
            "allowsManyChildren":false,
            "hasContentProperty":true,
            "isContentPropertyViewType":false,
            "contentPropertyTypeName":"System.String",
            "dimensions":{
               "x":135,
               "y":375.9,
               "width":176.2,
               "height":19
            },
            "children":[],
            "properties":[],
            "attachedProperties":null,
            "events":[]
         }
      ],
      "properties":[],
      "attachedProperties":null,
      "events":[]
    },
   "unhandledExceptionOccurred":false,
   "exceptionMessage":null,
   "time":"2017-09-26T08:29:40.869915-07:00",
   "action":"GetVisualTreeResponse",
   "messageId":"a2a6d2d9-d5ed-493a-a21b-eb1ca06b4a49",
   "nextSuggestedMessage":null
}
```

