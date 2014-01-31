This page describes the REST endpoints served by blacktiger.


## /rooms
This endpoint serves information about meeting rooms.

### GET /rooms

### GET /rooms/{roomid}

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