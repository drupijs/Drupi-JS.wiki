ActionBars only work on 1.9+ while Titles work with 1.8+

```javascript
manager.createCommand("test", "Simple test command", "test")

//The fadein, stay and fadeout are in ticks.
//manager.sendTitle(player, title message, subtitle message, fadein, stay, fadeout);
//manager.sendActionBar(player, actionbar message);
function test(sender, args) {
	var player = cast.asPlayer(sender);
	manager.sendTitle(player, "test", "test", 10, 60, 10);
	manager.sendActionBar(player, "REeee");
}
```