### Structor tutorial: "ToDo List with ReactJS and Redux"

### Intro

Here you can find how React components and Redux infrastructure can be designed and created easily in Structor for simple example - ***Todo List***.

We're going to create a simple component which is a classic ***Todo List*** with filters.

It is highly recommended to get familiar with React and Redux before continue reading this tutorial.

In addition, you may watch [a video for this tutorial here.](https://youtu.be/PggnIYdaJFI?list=PLAcaUOtEwjoR_U6eE2HQEXwkefeVESix1)

### Set up environment

Assuming that you have already installed Structor. If not, please install it from npm.

    npm i structor -g

First of all, we need to download a boilerplate for our Web app from [Structor Market](http://helmetrex.com). Structor offers two convenient mechanisms for doing this. 

The first one - create an empty folder and navigate into it, then start the builder. 

    mkdir structor-tutorial
    cd structor-tutorial
    structor

Structor runs as an HTTP server on local machine. So we have to open its address in the browser. Choose [bootstrap-prepack](https://github.com/ipselon/bootstrap-prepack) and start a cloning process. 

![](https://raw.githubusercontent.com/ipselon/structor/master/images/screen-boilerplates-gallery.png)

It will take two or three minutes. After a while, the workspace is opened with a blank page where the only one component exists.

The second one - download [bootstrap-prepack](https://api.github.com/repos/ipselon/bootstrap-prepack/zipball/master) from [Structor Market](http://helmetrex.com). Unpack all files in empty folder and run 

    npm install

 After finishing of node modules installation, run Structor in target folder

    structor

Structor runs as an HTTP server on local machine. Open your browser and enter  the address `localhost:2222/structor`

In the browser you will see starting page of the cloned project with one existing component

![](https://raw.githubusercontent.com/ipselon/structor/master/images/screen-empty-page-after-first-start.png)

That means Structor successfully downloaded the source code of the project and we can examine its structure using our favorite development environment. 

```
.structor/
build-conf/
public/
server/
src/
 |--client/
 |--server/
...
README.md
package.json
server.js
```

* `.structor` folder is a metadata folder for Structor, you may read about its [content](https://github.com/ipselon/bootstrap-prepack/wiki/The-source-code-structure) in Wiki pages of bootstrap-prepack repo on GitHub.

* `build-conf` has build configuration files.

* `public` is an output folder for webpack which will build exported pages in the final.

* `server` folder is here because bootstrap-prepack has an example of back-end server which use this folder. We don’t need it in our application so far. We can delete it.

* `src` folder includes sources for client and server parts of the application. We don’t need server part, so, delete it.

* standard files for GitHub and npm. 

* `server.js` - the Express server script which we will run after the final build of our application.

As a final preparation of the source code before the design stage we have to edit the express server startup methods in `server.js` file. We have to remove methods of data reading from local files.

```diff
var fs = require('fs-extra');
var path = require('path');
var request = require('request');
var express = require('express');
var rewrite = require('express-urlrewrite');
var bodyParser = require('body-parser');
var serverAPI = require('./server/api');

var app = express();

app.set('port', (process.env.PORT || 3000));

-serverAPI.setCurrentWorkingDirPath(path.join(__dirname, 'server'));
-
-app.get('/api/readData', function(req, res){
-
-    serverAPI.readDataFile()
-        .then( function(response){
-            response = response || {};
-            res.send(response);
-        })
-        .catch( function(err){
-            var errorMessage = err.message ? err.message : err;
-            res.writeHead(500, errorMessage);
-            res.end(errorMessage);
-        });
-
-});
-
// Routes for real application with React-Router

app.use('/resources', express.static(path.join(__dirname, 'public/resources')));
app.use('/images', express.static(path.join(__dirname, 'public/images')));
app.use(rewrite('/*', '/index.html'));
app.use('/', express.static(path.join(__dirname, 'public')));

app.listen(app.get('port'), function() {
  console.log('Server started: http://localhost:' + app.get('port') + '/');
});
```

Now it is very important to get familiar with the structure of the source code of a client part. Bootstrap-prepack is using the Redux implementation of the Flux architecture, so, it’s highly recommended to know how it works. Also, this is an important part of our tutorial because current prepack has the source code generator which generates a number of files for Redux action creators along with reducers and other Redux stuff.

```
src/
 |--client/
     |--actions/
     |--api/
     |--assets/
     |--components/
     |--middleware/
     |--reducers/
     |--routes/
     |--store/
```

* `actions` folder includes groups of action creators and action handlers (aka reducers). You can get familiar with the flux-standard-actions if you visit these links [redux-actions](https://github.com/acdlite/redux-actions), [redux-promise](https://github.com/acdlite/redux-promise) . All actions are listed in index.js file - this is needed by Redux container generator.

* `api` folder holds files with API methods of our app.

* `assets` folder is for CSS, fonts, and other styling and helpful stuff.

* `components` folder has the source code of our components.

* `middleware` contains Redux middleware files.

* `reducers` folder contains only one file for the combining of root reducer from action handlers in actions folder.

* `routes` is a place where Structor exports all pages components and routes configuration for react-router. We can delete it because Structor will create it while exporting.

* `store` is intended to contain 2 files for Redux initial stage and store creator function.

### Design stage

There is a top toolbar with page controls and undo button in the top of Structor's workspace. Page controls allow to switch workspace to another page, add a new page or duplicate current one. Also, here you can change the width of the page’s viewport.
