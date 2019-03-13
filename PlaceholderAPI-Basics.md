**SPIGOTMC ONLY**
Bedrock not supported yet!

Here we send an example text that includes some placeholders from [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)and we're registering our own placeholders

For this feature, you need to have [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) installed!

```javascript
function PlayerJoinEvent(event){
    var player = event.getPlayer();
    //Setting a text to use other placeholders from placeholderapi
    var text = placeholderapi.setPlaceholders(player, "Balance: %vault_eco_balance% - Example Drupi placeholder: %drupi_test%");
    player.sendMessage(text);
}


//Here we listen for an placeholder request event
function onPlaceholderRequest(event){
    /*
        event.getPlayer();
        event.getIdentifier();
        event.getPrefix();
        event.getResult();
        event.setResult();
    */
    //If the placeholder is %drupi_test%
    if(event.getIdentifier() == "test"){
        //then respond with "Hello %player%!"
        event.setResult("Hello " + event.getPlayer().getName() + "!");
    }
    //else then send null
    return null;
}
```