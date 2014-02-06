## /rooms
This endpoint serves information about meeting rooms.

#### GET /rooms
Returns by default an array of room id's accessible by the current user. `Admin` users will have access to all rooms. An ordinary user will typically only be able to access a single room.

**Example Response**
```javascript
['09991', '09992']
```

#### GET /rooms?mode=full
It is also possible to request full information about the rooms. The array will then contain full javascript objects of the room instead.

**Example Response**
```javascript
[{
    id: '09991',
    displayName: 'DK-9000-1 Aalborg, sal 2',
    contact: {       
        name: 'Michael Stenner'
        phoneNumber: '+4512345678',
        email: 'example@mail.dk'
    }
}, .... ]
```

#### GET /rooms/{roomid}
Returns an object describing general data about the meeting room.

**Example Response**
```javascript
{
    id: '09991',
    name: 'DK-9000-1 Aalborg, sal 2',
    contact: {       
        name: 'Michael Stenner'
        phoneNumber: '+4512345678',
        email: 'example@mail.dk',
        comment: 'I'll fix it!'
    }
}
```

#### POST /rooms/{roomid}
Updates the information about the room. It is not possible to change `id` or `name`.

**Example Request**
```javascript
{
    id: '09991',
    name: 'DK-9000-1 Aalborg, sal 2',
    contact: {       
        name: 'Michael Stenner'
        phoneNumber: '+4512345678',
        email: 'example@mail.dk',
        comment: 'I'll fix it!'
    }
}
```
