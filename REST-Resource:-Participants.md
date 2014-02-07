This resource serves information about participants in a given room. Admin can work with participants in any room, but other can only work with the rooms they have been given access to(normally just one room).

## GET /rooms/{roomid}/participants
Retrieves a list of participants in the specified room.

**Example Response**
```javascript
[
    {
        userId: 1,
        muted: false,
        host: true,
        phoneNumber: 'PC-xxxxxxxx',
        dateJoined: 1349333576093,
        name: 'Testsal',
        commentRequested: false
    },{
        userId: 2,
        muted: true,
        host: false,
        phoneNumber: 'PC-xxxxxxxx',
        dateJoined: 1349333576093,
        name: 'John Doe',
        commentRequested: true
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