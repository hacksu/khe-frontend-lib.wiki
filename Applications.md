### Common Errors
If there are error from the server, it is likely that one or more required parameters are null or invalid.
See the error message for more information.


### Methods
Get the application for the logged in user <br>
```
// this returns a Promise<Application>
wrapper.applicationManager.getApplication()
```

You are also able to specifiy a different user application
```
wrapper.applicationManager.getApplication(otherUser: User)
```

Saving the current user's application
```
let app = ... //the application from the previous steps
wrapper.applicationManager.saveApplication(app)
```

You can also specify the user of the application you want to save
```
let app = ... // application from above
let user = ... // another user
wrapper.applicationManager.saveApplication(app, user)
```