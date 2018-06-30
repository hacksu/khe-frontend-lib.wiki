Given an ApiWrapper object `wrapper`, the user manager can be accessed using `wrapper.userManager`.

### Create a user
```
createUser(email: string, password: string) => Promise
```

### Login 
```
login(email: string, password: string) => Promise
```

### Auto log in
When a user logs in, that user's credentials get saved to their browser. Auto log in lets you get a user's credentials if they've been stored to their browser.
```
getLocalUser() => 
```

### Logout

```
logout() => void
```

### Practical example

This uses the wrapper object that we explained on the [homepage of this wiki](https://github.com/hacksu/khe-frontend-lib/wiki). 

```
function register(email, pass) {
  // Note that I'm using the arrow operator => here. It's just shorthand for declaring a callback function
  wrapper.userManager.createUser(email, pass).then(() => {
    console.log("User created!");
  }).catch((err) => {
    console.error("Error creating user:", err);
  })
}

function login(email, pass) {
  wrapper.userManager.login(email, pass).then(() => {
    console.log("User logged in!");
  }).catch((err) => {
    console.error("Error logging user in:", err);
  })
}

function autoLogin() {
  var user = wrapper.userManager.getLocalUser();
  if (user.key) {
    console.log("A user was auto-logged in! Here's their info: ", user);
  } else {
    console.log("No user credentials saved to this browser. Try manually logging in!");
  }
}

function logout() {
  wrapper.userManager.logout().then(() => {
    console.log("User logged out!");
    // Make sure to clear user's data out of the front end here!
  }).catch((err) => {
    console.error("Error creating user:", err);
  })
}