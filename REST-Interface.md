This page describes the REST endpoints served by blacktiger.


## /rooms
This endpoint serves information about meeting rooms.

### GET /rooms
Returns by default an array of room id's accessible by the current user. Admin users will have access to all rooms.

**Example**
```javascript
['09991', '09992']
```

### GET /rooms?mode=full
It is also possible to request full information about the rooms incl. participants in the room. The array will then contain full javascript objects instead.

**Example**
```javascript
{
    id: '09991',
    displayName: 'DK-9000-1 Aalborg, sal 2',
    technicalSupervisor: {       
        name: 'Michael Stenner'
        phoneNumber: '+4512345678',
        email: 'example@mail.dk'
    },
    participants: [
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
}
```

### GET /rooms/{roomid}
Returns an object describing general data about the meeting room: id, name, supervisor etc.

**Example**
```javascript
{
    id: '09991',
    displayName: 'DK-9000-1 Aalborg, sal 2',
    technicalSupervisor: {       
        name: 'Michael Stenner'
        phoneNumber: '+4512345678',
        email: 'example@mail.dk'
    }
}
```

### GET /rooms/{roomid}/participants

### GET /rooms/{roomid}/participants/changes

### POST /rooms/{roomid}/participants/{participantId}/kick

### POST /rooms/{roomid}/participants/{participantId}/mute

### POST /rooms/{roomid}/participants/{participantId}/unmute

## /reports
This endpoint serves log information about calls made to the meeting rooms.

### GET /reports

## /phonebook
This endpoint serves a phonebook shared among all meeting rooms.

### GET /phonebook/{phoneNumber}

### POST /phonebook/{phoneNumber}

## /system
This endpoint serves general information about the system.

### GET /system