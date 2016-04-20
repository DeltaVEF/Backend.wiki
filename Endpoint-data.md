All data must be in JSON format with the header `Content-Type: application/json`.

###Rooms

`POST /rooms`

```
{
    "title": <title>
}
```

`GET /rooms/:room_id`

```
RETURNS
{
    "error": false
    "data": {
        "_id": "tPpiKfGYX8",
        "title": "",
        "code": "8UWKXXHR13",
        "startDate": "2016-4-20 14:04 GMT+0200",
        "endDate": null,
        "markers": [{
            "_id": "HCTA0P60ZI",
            "timestamp": "2016-4-20 14:50 GTM+0200",
            "text": "",
            "author": {
                "_id": "48E65Z86MV",
                "firstName": "John",
                "lastName": "Doe"
            }
        }]
    }
}
```

`PUT /rooms/:room_id`


```
{
    "title": <title>
}
```

`POST rooms/:room_id/join`

```
{
    "code": <code>
}
```

###Markers

`POST rooms/:room_id/markers`

```
{ }
```

`PUT rooms/:room_id/markers/:marker_id`

```
{
    "text": <text>
}
```

`DELETE rooms/:room_id/markers/:marker_id`

```
{ }
```