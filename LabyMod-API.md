A quick example on how to send a server switch packet using the labymod api
Api Docs: https://docs.labymod.net/pages/server/server_switch/
```js
manager.createCommand("sn10hub", "ree", "testCommand");

function testCommand(sender, args){
    var player = cast.asPlayer(sender);
    LabyModAPI.sendServerMessage(player, "server_switch", JSON.toGson({"title": "SN10Hub", "address": "mc.sn10hub.xyz", "preview": true}))
}
```