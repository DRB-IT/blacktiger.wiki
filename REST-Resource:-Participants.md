This resource serves information about participants in a given room. Admin can work with participants in any room, but other can only work with the rooms they have been given access to(normally just one room).

## GET /rooms/{roomid}/participants
Retrieves a list of participants in the specified room.

**Example Response**
```javascript
[
    {
        "callerId": "H45-0000",
        "channel": "SIP__1",
        "muted": false,
        "phoneNumber": "+4522000000",
        "dateJoined": 1349333576093,
        "name": "Testsal",
        "type": "Hall",
        "host": true
    },{
        "callerId":"L00000000",
        "channel":"SIP___L00000000-00000004",
        "muted":true,
        "phoneNumber":"+4599999900",
        "dateJoined":1414353006342,
        "name":"John Does",
        "type":"Sip",
        "host":false
    }
]
```

## DELETE /rooms/{roomid}/participants/{participantId}
Kicks a participant from a meeting room. This method does not return any data, but HTTP code will describe status:
* 200: OK
* Otherwise: Failed

## POST /rooms/{roomid}/participants/{participantId}/muted
Changes muteness for a participant in a meeting room by accepting a boolean value('true'/'false'). This method does not return any data, but HTTP code will describe status:
* 200: OK
* Otherwise: Failed

**Example Request**
```javascript
true
```