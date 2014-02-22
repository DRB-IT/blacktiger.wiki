The endpoint gives access to create a user and retrieve a users username and password via secure methods. The user logins can then be used for calling in via SIP.

## GET /sipaccounts?key=\<key-from-mail\>&phoneNumber=\<users phone number\>
For security purposes this method cannot list users. It can only search and find a user if the correct parameters(key & phoneNumber) are given upon the request. This method will return an array with one object if there is a match - otherwise the array will be empty.

## POST /sipaccounts
Creates a new user.

**Example Request**
```javascript
{
    phoneNumber: '+4512121212',
    name: 'John Doe',
    email: 'john@doe.com'
}
```