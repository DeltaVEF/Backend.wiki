The application knows two different concepts: rooms and markers. The data for these rooms and markers can be retrieved from- and put into the database via a REST API built with Express.js.

###Rooms

* `room/join/:room_id` is a POST request and can return an `HTTP-code` of **200 OK** when the user is allowed to do so with the provided information. When the data is incorrect, the API will return an `HTTP-code` of **403 Forbidden**.
* `room/create` is a POST request and can return an `HTTP-code` of **201 Created** when the user is allowed to do so. When the user is not allowed to do so or any data is incorrect, the API will return an `HTTP-code` of **400 Bad request**.
* `room/data/:room_id` is a GET request and can return an `HTTP-code` of **200 OK** when the data is found of the room with that specific ID. When the room is not found, the API will return an `HTTP-code` of **404 Not found**.
* `room/data/edit/:room_id` is a POST request and can return an `HTTP-code` of **200 OK** when the data is correctly provided. When the user is not allowed to do so or any data is incorrect, the API will return an `HTTP-code` of **400 Bad request**. 

###Markers

* `marker/create/:room_id` is a POST request and can return an `HTTP-code` of **200 OK** when the user is allowed to do so. When the user is not allowed to do so, the API will return an `HTTP-code` of **403 Forbidden**.
* `marker/fill/:room_id/:marker_id` is a POST request and can return an `HTTP-code` of **200 OK** when the user is allowed to do so. When the user is not allowed to do so or any data is incorrect, the API will return an `HTTP-code` of **400 Bad request**. When the room has been created, all the present people in the room will get a push notification.
* `marker/remove/:room_id/:marker_id`is a POST request and can return an `HTTP-code` of **200 OK** when the user is allowed to do so. When the marker doesn't exist in the room, the API will return an `HTTP-code` of **404 Not found**.