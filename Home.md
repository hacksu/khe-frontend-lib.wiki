Welcome to the khe-frontend-lib wiki!

The goal of the khe-frontend-lib is to pull the connection logic out of the frontend project so that it may be reused from year to year.

Install the the library from GitHub using NPM:
```
npm install https://github.com/hacksu/khe-frontend-lib.git --save
```

The first step to using the frontend library is to create a new ApiWrapper object. Here's an example of how to do that:
```
// Importing the ApiWrapper object from the npm package we installed
import { ApiWrapper }from 'khe-frontend-lib';
...
// This assigns a new variable 'wrapper' with credentials that will let you interface w the api!
// Make sure you don't commit the credentials to a public repo 
// Also note that `let` is just a variation of `var`
let wrapper = new ApiWrapper({
      api_base: 'http://localhost:3000/test',
      client_id: 'test_frontend_lib'
});
```
Make sure that `api_base` is the route to your KHE server and that `client_id` is listed in the config file of the server. If the client id is incorrect, authenticated requests fail with http code 400.

