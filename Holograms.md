Plugin: [https://www.spigotmc.org/resources/holograms.4924/](https://www.spigotmc.org/resources/holograms.4924/)

```javascript
//Get HologramManager
holograms.HologramManager();

//Creating a new hologram
holograms.Create("TestHologram", player.getLocation());

//Getting our hologram that we just created
var hologram = holograms.Get("TestHologram");

//Moving our hologram to our player
holograms.Move(hologram, player.getLocation());

//Hiding it
holograms.Hide(hologram);

//Showing it again
holograms.Show(hologram);

//Checking if its visible (Return a Boolean)
holograms.IsVisible(hologram);

//Adding a line
holograms.AddTextLine(hologram, "New Line right here! :O");

//Remove a line
holograms.RemoveLine(hologram, 0); //Starts at 0

//Seting a line
holograms.SetLine(hologram, 0, "A new line xd.")
```