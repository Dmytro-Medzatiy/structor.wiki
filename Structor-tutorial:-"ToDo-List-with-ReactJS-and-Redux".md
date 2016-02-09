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

* the last file is an Express server script which we will run after the final build of our application.
