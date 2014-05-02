This endpoint serves information about meeting rooms.

## GET /rooms
Returns by default an array of room objects accessible by the current user. `Admin` users will have access to all rooms. An ordinary user will typically only be able to access a single room.

**Example Response**
```javascript
[{
    "id": "09991",
    "name": "DK-9000-1 Aalborg, sal 2",
    "contact": {       
        "name": "Michael Stenner"
        "phoneNumber": "+4512345678",
        "email": "example@mail.dk",
        "comment": "I'll fix it"
    },
    "postalCode": "9000",
    "city": "DK-9000-1 Aalborg",
    "hallNumber": "sal 2",
    "phoneNumber": "+4500000000",
    "countryCallingCode": "45"
}, .... ]
```

## GET /rooms/{roomid}
Returns an object describing general data about the meeting room.

**Example Response**
```javascript
{
    "id": "09991",
    "name": "DK-9000-1 Aalborg, sal 2",
    "contact": {       
        "name": "Michael Stenner"
        "phoneNumber": "+4512345678",
        "email": "example@mail.dk",
        "comment": "I'll fix it"
    },
    "postalCode": "9000",
    "city": "DK-9000-1 Aalborg",
    "hallNumber": "sal 2",
    "phoneNumber": "+4500000000",
    "countryCallingCode": "45"
}
```

## POST /rooms/{roomid}
Updates the information about the room. REMARK: Only contact info can be changed. Changes to information about the room will be ignored.

**Example Request**
```javascript
{
    "id": "09991",
    "name": "DK-9000-1 Aalborg, sal 2",
    "contact": {       
        "name": "Michael Stenner"
        "phoneNumber": "+4512345678",
        "email": "example@mail.dk",
        "comment": "I'll fix it"
    },
    "postalCode": "9000",
    "city": "DK-9000-1 Aalborg",
    "hallNumber": "sal 2",
    "phoneNumber": "+4500000000",
    "countryCallingCode": "45"
}
```
