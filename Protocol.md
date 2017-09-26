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
    



