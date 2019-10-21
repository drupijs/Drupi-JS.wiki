Example:
```js
var scriptFile = manager.getFile("scripts/test", "test.js");

manager.eval(scriptFile);

//With callback
manager.eval(scriptFile, function(){
    logger.info("Done.");
});
```