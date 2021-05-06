[Communication between the various modules and service](Internal-services-communication-module) and [between the server and the clients](Websockets-communication) is based on standardized messages and events. All of the messages and events are serialized and defined with the [protocol buffers (probuf)](https://developers.google.com/protocol-buffers) mechanism.

Since clients could be implemented in any language and will need to reuse the messages structure, an external repository, [opentera-messages](https://github.com/introlab/opentera_messages), is used for that purpose.

## Message wrappers

### General message wrapper (TeraMessage)
All messages that are going out through the [websocket channels](Websockets-communication) to the clients are wrapped in the [`TeraMessage`](https://github.com/introlab/opentera_messages/blob/master/proto/TeraMessage.proto) structure.

The wrapper is quite simple and only contains an `Any` field. Since protobuf's Any allows for type detection, this allows the client to identify the type of the content of the message without explicitly having to try to cast to any known type and see if it makes senses.

`TeraMessage` wrapper is currently not used for internal message communications.

### Event wrapper (TeraEvent)
All events going in and out of the OpenTera server are wrapped in a [`TeraEvent`](https://github.com/introlab/opentera_messages/blob/master/proto/TeraEvent.proto) structure. 

The `Header` part of the event is self-explanatory. The `topic` field is used as a way to identify the [internal communication system](Internal-services-communication-module) topic being used to send that event.

A single `TeraEvent` wrapper can contains multiple events, if needed.

Same as with `TeraMessage`, the `Any` field in that structure allows for easier type detection in the receiver.

### Module message wrapper (TeraModuleMessage)
Message that are adressed to one of the module are wrapped in a [`TeraModuleMessage`](https://github.com/introlab/opentera_messages/blob/master/proto/TeraModuleMessage.proto).

The `Header` part of the message is self-explanatory. `seq` is a unique sequence number, while `source` contains who is sending the message to the module, while the `dest` contains the specific module topic.

A single `TeraModuleMessage` can contain multiple, if needed.

Same as with `TeraMessage`, the `Any` field in that structure allows for easier type detection in the receiver.

## Specific events messages