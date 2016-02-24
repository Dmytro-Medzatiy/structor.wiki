### Structor tutorial: "ToDo List with ReactJS and Redux"

### Intro

Here you can find how React components and Redux infrastructure can be designed and created easily in Structor for a simple example - ***Todo List***.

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

In the browser, you will see starting page of the cloned project with one existing component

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

* `.structor` folder is a metadata folder for Structor, you may read about its [content](https://github.com/ipselon/bootstrap-prepack/wiki/The-source-code-structure) in Wiki pages of the bootstrap-prepack repo on GitHub.

* `build-conf` has build configuration files.

* `public` is an output folder for webpack which will build exported pages in the final.

* `server` folder is here because bootstrap-prepack has an example of back-end server which use this folder. We don’t need it in our application so far. We can delete it.

* `src` folder includes sources for client and server parts of the application. We don’t need server part, so, delete it.

* standard files for GitHub and npm. 

* `server.js` - the Express server script which we will run after the final build of our application.

As a final preparation of the source code before the design stage, we have to edit the express server startup methods in `server.js` file. We have to remove methods of data reading from local files.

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

* `actions` folder includes groups of action creators and action handlers (aka reducers). You can get familiar with the flux-standard-actions if you visit these links [redux-actions](https://github.com/acdlite/redux-actions), [redux-promise](https://github.com/acdlite/redux-promise) . All actions are listed in the index.js file - this is needed by Redux container generator.

* `api` folder holds files with API methods of our app. We don't need it in this tutorial, so, you can delete it.

* `assets` folder is for CSS, fonts, and other styling and helpful stuff.

* `components` folder has the source code of our components.

* `middleware` contains Redux middleware files.

* `reducers` folder contains only one file for the combining of root reducer from action handlers in actions folder.

* `routes` is a place where Structor exports all pages components and routes configuration for react-router. We can delete it because Structor will create it while exporting.

* `store` is intended to contain 2 files for Redux initial stage and store creator function.

### Design stage

There is a top toolbar with page controls and undo button in the top of Structor's workspace. Page controls allow to switch workspace to another page, add a new page or duplicate current one. Also, here you can change the width of the page’s viewport.

![](https://raw.githubusercontent.com/ipselon/structor/master/images/structor-pages-control.png)

To explore all available components in the current project click on “plus” button on the left-side bar. There are groups of components on left-side panel. By clicking on a group’s label, we open the list of components inside the group.

When a component’s item is selected in the list, we can choose a variant of the component by clicking on its label or see a preview by clicking on external link sign.

Selected component will be automatically copied into Structor’s clipboard. Structor uses copy & paste approach to place components on the page instead of drag & drop.

![](https://raw.githubusercontent.com/ipselon/structor/master/images/structor-available-componens.png)

As far as we use Bootstrap framework, first of all, we have to put Grid component on the page. Select one of the predefined variants and replace existing h3 component on the page with Grid component in the clipboard. To do that we have to select the h3 component on the page and choose option “Replace” from the component toolbar. 

![](https://raw.githubusercontent.com/ipselon/structor/master/images/structor-replace-component.png)

As you already saw, we need to select a component by clicking on it in order to manipulate it on the page. Also, if you have to select component which is not accessible to direct selection by clicking there is a breadcrumbs which helps to correct the selection.

Now select the second Row in Grid component through the breadcrumbs and delete it by clicking on trash can button on the components toolbar. Additionally, you may use the keyboard shortcut and press Del or Backspace key. 

All Structor’s shortcuts are described in Wiki pages on GitHub here: [Structor shortcuts](https://github.com/ipselon/structor/wiki/Structor-shortcuts).

![](https://raw.githubusercontent.com/ipselon/structor/master/images/structor-breadcrumbs.png)

Add a style to the Grid: marginTop with value 4em. 

In Structor we have two ways to add properties to the component. 

The first is to open options dialog and type props values in JSON format on the properties tab. 

The second way to add or change props values is using quick props panel. Click on the brush button on the left-side bar and a panel on the right side of the workspace will appear. On this panel, you can see what properties are already set to the component and you can change them consequently. You can click on the plus button and type the name of the property and its value to add new props. 

For example, set style marginTop here as well as we did it through the options dialog.

![Structor-set-props-qiuck-panel_todo.png](https://github.com/Dmytro-Medzatiy/structor_todo/blob/master/Structor-set-props-qiuck-panel_todo.png?raw=true)

Now let's make the current page more responsive to changing the page width. Left two Cols components in Row, except make them invisible while page has a small width. 

Use a tree view of the page’s structure for the faster navigation. Click on the code button on the left-side bar and panel with a tree view will appear in the bottom of the workspace. Here we can select components as well as we are selecting them on the page or in the breadcrumbs.

Find the first Col component in the Row and add the className property using quick props panel. The same property I've added to the third Col in the Row. Then delete Panel components in each column.

![](https://raw.githubusercontent.com/ipselon/structor/master/images/structor-tree-view-selection.png)

And the last, we have to change the property of the middle column for a small width. Try to shrink the width of the page to check if it works correctly.

From this state, we can start to compose UI for _ToDo_. 

### UI composition

We have a blueprint of UI where future components were outlined. As you can see, there are four components on the blueprint. The first is a form, the second is a table were github data will be presented. The third and the fourth components are simple components which represent header and row in the table.

![](https://github.com/ipselon/structor/blob/master/images/blueprint.png)

According to the blueprint, we have to add something that will contain inputs and button. Place standard HTML form on the page instead of Panel in Col component, but let's do that in some different way than you already used previously. 

When a component on the page is selected a toolbar appeared. On this toolbar, you can see a set of buttons for quick adding new component relatively the selected one. So, we can add a new component above or below selected one, either as the first or as the last child. Also, we can wrap or replace selected component with a new one.

Click on "Replace" button and an input field will appear in which you can type the name of the required component. And if you tap the return button and there is such name in the list of available components, a new component will be added to the page instead of selected one.

![](https://raw.githubusercontent.com/Dmytro-Medzatiy/structor_todo/master/Structor-set-props-qiuck-panel_todo.png)

Put a Grid component with two columns in the empty form. And delete not necessary panels from columns. Then place a Bootstrap Input component into the first Col. 

And now we have to learn how to copy components. In order to copy a component, select it and choose copy button from the toolbar. Now component copied into the clipboard.

It is worth to explain that when clipboard contains a component all buttons in the toolbar are changed and execute different pasting actions. You can clear clipboard or execute paste action and the toolbar will be changed back.

![](https://raw.githubusercontent.com/ipselon/structor/master/images/structor-copied-in-clipboard.png)

So, select the column and choose insert into as the first element. Now input is copied. You can use keyboard shortcuts to operate faster.

I think that you already learned enough to understand how to compose and manipulate components in Structor. That’s why you have to compose without directives here. I need to say that in the final composition the form will have only one input field and the table will have only three columns.

In addition, I want to say that every component or composition of components on the page can be saved as a variant of root component. So, you may create your own templates of compositions and reuse them.

Here is the final composition of UI:

![](https://raw.githubusercontent.com/ipselon/structor/master/images/structor-final-composition.png)

Now we have to create a real React components connected with Redux. How to do this read in the second part of this tutorial.