This endpoint serves a phonebook shared among all meeting rooms. Only accessible by users with the `ROLE_HOST` role.

## GET /phonebook
Retrieves all numbers in the phonebook. Only accessible by users with the `ROLE_ADMIN` role..

*Example Reponse
```javascript
[
    '+4512345678',
    '+4587654321'  
]
```

## GET /phonebook/{phoneNumber}
Retrieves the name related to the phoneNumber.

**Example Response**
```javascript
"John Doe"
```

## POST /phonebook/{phoneNumber}
Updates the name for the given phone number.

**Example Request**
"Jane Doe"