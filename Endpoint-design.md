The application knows two different concepts: rooms and markers. The data for these rooms and markers can be retrieved from- and put into the database via a REST API built with Express.js.

###Status codes
The API has a few default status codes that can be returned.

* `200 OK` indicates the successful execution of a request.
* `401 UNAUTHORIZED` indicates that a user is not allowed to perform a given request. The response body *could* include an explanation or actions required to gain access.
* `400 BAD REQUEST` indicates that the request was improperly formatted. The response body *will* explain what went wrong. The client *should not* repeat the request without modifications.
* `404 NOT FOUND` indicates that a requested resource does not exist. 

###Rooms

* `POST rooms` is used to create a new room
* `GET rooms/:room_id` is used to request the details of a given room
* `PUT rooms/:room_id` is used to update the details of a given room
* `PUT rooms/:room_id/close` is used to close the room
* `POST rooms/:room_id/join` is used to join a given room

###Markers

* `POST rooms/:room_id/markers` is used to create a new marker for a given room.
* `PUT rooms/:room_id/markers/:marker_id` is used to update details for a marker, such as adding a message to it.
* `DELETE rooms/:room_id/markers/:marker_id` is used to remove an existing marker.