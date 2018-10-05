From your `ApiWrapper`1, get the `liveManager` interface.
```
let liveWrapper = wrapper.liveManager
```

Get the updates that are already on the server.
```
liveWrapper.exisitingMessages().then((msgs) => {
    // Do something with the updates
    // each update has a the property 'text'
})
```

Then subscribe to get messages that are created after the page is started.
```
liveWrapper.SubscribeToMessages({
            onCreate: function(message) {
                console.log('event create');
            },
            onUpdate: function(message) {
                console.log('event update');
            },
            onDelete: function(message) {
                console.log('event delete');
            }
});
```