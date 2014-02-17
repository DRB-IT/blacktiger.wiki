This resources retreives events from the server.

## GET /events[?since=\<timestamp\>&rooms=\<roomid\>,...]
Used for retrieving events for all rooms via Long-Polling. When requesting the client can specify a timestamp to filter the events. All events since the given timestamp will be sent back immediately. 

Otherwise the server will block this request until one of 2 things occur:
1. And event occurs in the specified room.
2. 60 seconds has passed since the request was received.

The request will always return an object that contains the servers timestamp(for use in next request) and an array of events. If the request was ended before any events were available to send(60 seconds had passed), then the array will be empty.

**Example Response - Join Event**
```javascript
{
    timestamp: 1349333576093,
    events: [
        {
            type:'Join', 
            room: 'DK-9000-2',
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

**Example Response - CommentRequest Event**
```javascript
{
    timestamp: 1349333576093,
    events: [
        {
            type:'CommentRequest', 
            room: 'DK-9000-2',
            userId: 2
        }
    ]
}
```

**Example Response - CommentRequestCancel Event**
```javascript
{
    timestamp: 1349333576093,
    events: [
        {
            type:'CommentRequestCancel', 
            room: 'DK-9000-2',
            userId: 2
        }
    ]
}
```

**Example Response - Leave Event**
```javascript
{
    timestamp: 1349333576093,
    events: [
        {
            type:'CommentRequestCancel', 
            room: 'DK-9000-2',
            userId: 2
        }
    ]
}
```