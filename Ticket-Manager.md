### Submit a Ticket
```
submitTicket(subject: String, body: String, email: String, name: String)
        : Promise
```

### Practical example

This uses the wrapper object that we explained on the [homepage of this wiki](https://github.com/hacksu/khe-frontend-lib/wiki)

```

var subject = "Example Ticket Subject";
var body = "Dear khe staff, pls give me big money to come to khe";
var email = "testboy@example.com"
var name = "Test Boy"

wrapper.submitTicket(subject, body, email, name).then(function() {
  console.log("Ticket submitted successfully!
}).catch(function(err) {
  console.error("Error submitting ticket: ", err);
});

```