Examples only
Request types supported:
* GET
* POST

**GET**
```javascript
var contentResponse = http.get("https://example.org/"); //Returns the content/body as a string
```

**POST**
```javascript
//Post a JSON Object
var contentResponse1 = http.post("https://example.org/", {"ID": 1}); //Returns the content/body as a string
var contentResponse2 = http.post("https://example.org/", "hello"); //Returns the content/body as a string
```

It will automaticly change the content-type to plain or Json