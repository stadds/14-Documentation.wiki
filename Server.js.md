# Server.js

This file handles the initialization of our express app (our server), syncing our database, and initializing our routes.

***
The beginning lines import the necessary modules needed to implement our express app

```javascript
1  // Requiring necessary npm packages
2  var express = require("express");
3  var session = require("express-session");
```
and imports our custom middleware we defined in the config folder > passport file , for authentication
```javascript
4  // Requiring passport as we've configured it
5  var passport = require("./config/passport");
```

***
Next up we configure the port we want to listen at (either one set in the .env file or 8080 if the .env doesn't exist)
```javascript
8  var PORT = process.env.PORT || 8080;
```
as well as creating a database variable called "DB" which imports the Sequelize models we set up in the models folder. 
```javascript
9  var db = require("./models");
```

***
Configure the express app
```javascript
var app = express();
app.use(express.urlencoded({ extended: true }));
app.use(express.json());
app.use(express.static("public"));
```

```javascript

```


```javascript

```


```javascript

```

