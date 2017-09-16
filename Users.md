# Creating Users

To create a new user in Parse, you do the following:

```javascript
var user = new Parse.User();
user.set('username', <insert username and/or email here>);
user.set('password', <password goes here>);
user.set('email', <email goes here if we separate email and username>);

user.signUp(null)
.then((user) => {
  // insert anything you want to do with the user here
})
.catch((err) => {
  // error handling goes here (ex: no connection, duplicate user (code 202), ...)
});
```

# Login && Logout

Logging in is also straightforward:

```javascript
Parse.User.logIn(<username>, <password>)
.then((user) => {
  // post-login code goes here
})
.catch((err) => {
  // error handling (ex: invalid credentials (code 101), ...)
});
```

Once you're in, you can get the current user's information with

```javascript
var currentUser = Parse.User.current();
```

As with other Parse Objects, their data is accessible inside their attributes (ex. currentUser.attributes).

Yay sessions are also easy to do. To get the user's session token, you use: 

```javascript
var token = <user object here>.getSessionToken();
```

This will only work if the user is logged in. Apparently the user getting logged in is also saved to disk according to the Parse docs, whatever that means.

You can save this token to cookies or to local storage, because you can authenticate a user with it:

```javascript
Parse.User.become(token goes here)
.then((user) => {
  // successful login with token stuff
})
.catch((err) => {
 // oh no something went wrong
});
```

Logging out is easy:

```javascript
Parse.User.logOut()
.then((data) => {
  // sorry i dont know what gets returned here
})
.catch((err) => {
  // hopefully this block never gets executed
});
```

# User Data

Additionally, you can store any arbitrary key/value pairs in the users.

```javascript
<user object>.set(<keyname: string>, <value, whatever>);
<user object>.save()
.then((user) => {
  // do stuff
})
.catch((err) => {
 // do stuff because stuff didn't happen
});
```
