**JAVA AND BEDROCK EDITION API IS NOT THE SAME!**
Remember to change the code to match the software you're using! 

Here we send an example text that includes some placeholders from [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)and we're registering our own placeholders

For this feature, you need to have [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) installed!

Minecraft java edition:
```javascript
function PlayerJoinEvent(event){
    var player = event.getPlayer();
    //Setting a text to use other placeholders from placeholderapi
    var text = placeholderapi.translateString(player, "Balance: %vault_eco_balance% - Example Drupi placeholder: %drupi_test%");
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

Minecraft bedrock edition:
```javascript
//Setting a static placeholder when the scripts get loaded
placeholderapi.setStaticPlaceholder("drupiTest", "Hello Everyone!");

function PlayerJoinEvent(event){
    var player = event.getPlayer();

    //Setting an player based static placeholder
    placeholderapi.setPlayerPlaceholder("drupiTestPlayer", "Hello " + player.getName() + "!", player);

    //Setting a text to use other placeholders from placeholderapi
    var text = placeholderapi.translateString(player, "Balance: %vault_eco_balance% - Drupi placeholder (Static): %drupiTest% - Player based Drupi placeholder: %drupiTestPlayer%");
    player.sendMessage(text);
}
```