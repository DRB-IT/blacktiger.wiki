Blacktiger serves its data via a RESTful API. Please follow the following links to learn more about each resource.

It comes down to these Resource Endpoints:
* [[Rooms|REST-Resource:-Rooms]]
* [[Participants|REST-Resource:-Participants]]
* [[Events|REST-Resource:-Events]]
* [[System|REST-Resource:-System]]
* [[Phonebook|REST-Resource:-Phonebook]]
* [[Users|REST-Resource:-Users]]



## /rooms
This endpoint serves information about meeting rooms.

#### GET /rooms
Returns by default an array of room id's accessible by the current user. `Admin` users will have access to all rooms. An ordinary user will typically only be able to access a single room.

**Example Response**
```javascript
['09991', '09992']
```

#### GET /rooms?mode=full
It is also possible to request full information about the rooms incl. participants in the room. The array will then contain full javascript objects of the room instead.

**Example Response**
```javascript
[{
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
}, .... ]
```

#### GET /rooms/events
Used for retrieving events for all rooms via Long-Polling. Only Admin users can request this URL. When requesting the client can specify a timestamp to filter the events. All events since the given timestamp will be sent back immediately. 

Otherwise the server will block this request until one of 2 things occur:
1. And event occurs in the specified room.
2. 60 seconds has passed since the request was received.

The request will always return an object that contains the servers timestamp(for use in next request) and an array of events. If the request was ended before any events were available to send(60 seconds had passed), then the array will be empty.

**Example Response**
```javascript
{
    timestamp: 1349333576093,
    events: [
        {
            type:'Join', 
            participant: {
                userId: 2,
                muted: true,
                host: false,
                phoneNumber: 'PC-xxxxxxxx',
                dateJoined: 1349333576093,
                name: 'John Doe',
                commentRequested: false
            }
        }
    ]
}
```
#### GET /rooms/{roomid}
Returns an object describing general data about the meeting room including participants.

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

#### POST /rooms/{roomid}/contact
Updates the contact for the room.

**Example Request**
```javascript
{
    name: 'Michael Stenner'
    phoneNumber: '+4512345678',
    email: 'example@mail.dk',
    comment: 'I'll fix it!'
}
```

#### GET /rooms/{roomid}/events
Used for retrieving events via Long-Polling. When requesting the client can specify a timestamp to filter the events. All events since the given timestamp will be sent back immediately. 

Otherwise the server will block this request until one of 2 things occur:
1. And event occurs in the specified room.
2. 60 seconds has passed since the request was received.

The request will always return an object that contains the servers timestamp(for use in next request) and an array of events. If the request was ended before any events were available to send(60 seconds had passed), then the array will be empty.

**Example Response**
```javascript
{
    timestamp: 1349333576093,
    events: [
        {
            type:'Join', 
            participant: {
                userId: 2,
                muted: true,
                host: false,
                phoneNumber: 'PC-xxxxxxxx',
                dateJoined: 1349333576093,
                name: 'John Doe',
                commentRequested: false
            }
        }
    ]
}
```

#### DELETE /rooms/{roomid}/participants/{participantId}
Kicks a participant from a meeting room. This method does not return any data, but HTTP code will describe status:
* 200: OK
* Otherwise: Failed

#### POST /rooms/{roomid}/participants/{participantId}/muted
Changes muteness for a participant in a meeting room by accepting a boolean value('true'/'false'). This method does not return any data, but HTTP code will describe status:
* 200: OK
* Otherwise: Failed

**Example Request**
```javascript
true
```

## /reports
This endpoint serves log information about calls made to the meeting rooms.

#### GET /reports/{roomid}[?numbers={number1,{number2},...]
Retrieves the reports as an array of objects describing the calls made to the meeting room within **[which period? TBD]**.

**Example Response**
```javascript
[
    {
        phoneNumber: 'PC-+4512341234',
        name: 'John Doe',
        numberOfCalls: 3,
        totalDuration: 3212312,
        firstCallTimestamp: 1387400000
    },{
        phoneNumber: 'PC-+4543214321',
        name: 'Jane Doe',
        numberOfCalls:4
        totalDuration: 2441212,
        firstCallTimestamp: 1387400000
    }
]
```

## /phonebook
This endpoint serves a phonebook shared among all meeting rooms.

#### GET /phonebook/{phoneNumber}
Retrieves the name related to the phoneNumber.

**Example Response**
```javascript
"John Doe"
```

#### POST /phonebook/{phoneNumber}
Updates the name for the given phone number.

**Example Request**
"Jane Doe"

## /system
This endpoint serves general information about the system.

#### GET /system
Returns general information about the system. Only `Admin` users has access to this endpoint.

**Example**
```javascript
{
    cores: 24,
    load: {
        disk: 25.0,
        memory: 22.0,
        cpu: 0.3,
        net: 4.9
    },
    averageCpuLoad: {
        oneMinute: 0.1,
        fiveMinutes: 0.3,
        tenMinutes: 2.0
    }
}
```

## /users
The endpoint gives access to create a user and retrieve a users username and password via secure methods. The user logins can then be used for calling in via SIP.

#### GET /users?key=\<key-from-mail\>&phoneNumber=\<users phone number\>
For security purposes this method cannot list users. It can only search and find a user if the correct parameters(key & phoneNumber) are given upon the request. This method will return an array with one object if there is a match - otherwise the array will be empty.

#### POST /users
Creates a new user.

**Example Request**
{
    phoneNumber: '+4512121212',
    name: 'John Doe',
    email: 'john@doe.com'
}

