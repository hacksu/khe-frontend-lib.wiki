Given an ApiWrapper object `wrapper`, the user manager can be accessed using `wrapper.userManager`.

### Login 
```
login(email: string, password: string) => Promise
```
### Logout
```
logout() => void
```
### Create a user
```
createUser(email: string, password: string) => Promise
```