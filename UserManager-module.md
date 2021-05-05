TODO. 

* _Online_ state indicates that the specific object type (user, participant, device) has an active websocket connection. If the object hasn't established any persistent connection (when only using the [REST API](../Main-OpenTera-REST-API) for example), it will **not appear online**. It monitors the (UserEvent, DeviceEvent and ParticipantEvent messages)[../Messages-structure] to update this state.

* _Busy_ state indicated that the specific object type (user, participant, device) is currently in an active live session. It monitors the (JoinSessionEvent, StopSessionEvent, LeaveSessionEvent and JoinSessionReplyEvent)[../Messages-structure] to update this state.

* _Status_ state provide additional information related to an object, such as battery level or specific position in an environment. This is currently implemented as a JSON formatted string, so that each object can provides various status states depending on their type and needs.
