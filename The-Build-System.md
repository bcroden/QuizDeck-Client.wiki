Our build tool for this app is [Gulp](http://gulpjs.com/). Gulp is a node.js powered build tool written in javascript that focuses on file manipulation though streams and plugins.

Here is a list of tasks defined in our gulp file and what they do.

All you should need for development is to run `$ gulp` this will run the default gulp task.

| Task | Description |
|-------|-------|
| clean | Deletes our compiled/temp files from our workspace.| 
| vendor | Concatenates all of the 3rd party js libraries into a single vendor.min.js file. This helps to minimize load time by reducing the number of http requests the browser initially makes when fetching the page.|
| angular:config | Takes the environment variables specified in `src/app/app.config.json` and creates an angular module (app.config) containing those values as constants. This allows us to have different environments variables in our local environments for things like server urls. |
| angular:template | By default, angular will make an http request to fetch html template files used by components and routes. This task compiles all of our html templates into js and includes them in an angular module (app.templates). This way angular does not need to make any additional http requests when initially loading the page. |
| js | Takes all of the js source files for our app, annotates them with [ng-annotate](https://github.com/olov/ng-annotate), Minifies them and then concatenates them into a single `app.min.js` file. |
| html | Minifies our index.html file. |
| sass | This task takes all of the partial sass files (_*.scss) in the `src/styles/` directory and injects them into main.scss (in no particular order!), then compiles the sass code into css, minifies and concatinates the result into a `app.min.css` file. |
| build | Cleans and builds the entire project. |
| test | Cleans, builds and runs unit tests. This is what our CI server uses when testing our code. |
| tdd | Cleans, builds and runs unit tests, then watches for file changes and re-runs unit tests. |
| server | Starts the express server. |
| browser-sync | Proxies the express server on port 8081. It allows the browser to auto reload when changes to the source files are made. |
| watch | Watches for file changes and re-compiles affected source files. |
| default | This task runs tdd, watch, and browser-sync. So builds, tests, watches for file changes, and re-compiles on save. This is the task you should run every time before starting to develop. |