## Drupi uses global variables to give users access to the main features such as logger.
## Basic JavaScript API
```javascript
var server; return getServer();
var plugin; return DrupiJS Plugin MainClass;
var manager; return FunctionManager Class, Using to create Commands, Loops etc
var forms; return FormManager class, Using to get access to creating forms //Bedrock edition only
var http; return httpManager class, Using to make outgoing requests through the http protocol //Right now only get is supported
var cast; return CastManager class, Using to cast objects to players, string etc.
var logger; return Console Logger Input
var variable; return variableManager class, Using to store informations
var players; return All Online Players //Number
var scoreboard; return ScoreboardManager class, Used to create scoreboards.
var database; return DatabaseManager class, Used to connect to a database.
var placeholderapi; return PlaceholderAPIHook class, Used to interact with placeholder api.
var vault; return vaultAPIHook class, used to interact with vault
```