//Function name needs to be the same as the original Java event
```javascript
function PlayerJoinEvent(event){
    //Here we get our player from the event
    var player = event.getPlayer();
    //Here we send a welcome message to our player from the event
    player.sendMessage("welcome to Server!");
}
```
