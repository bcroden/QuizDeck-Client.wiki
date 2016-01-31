Our front-end dependencies are managed by [Bower](http://bower.io/). To add a new front-end dependency you will need bower installed.

Open a terminal and type `$ npm install -g bower` to install it globally.

#### Javascript

We concatenate all our 3rd party javascript files into a single `vendor.min.js`.

- Run `$ bower install <my-js-dependency-name> --save`
  - This will install the dependency into our `lib/` folder and update our bower.json to say that we have a new dependency installed.

- Update `gulpfile.js`.
  - Add the new dependency to the array in the vendor task.
  - Order matters, if library A depends on library B, library A will need to come after library B in the array.

- (Optional) Update Angular dependency list.
  - If the library you installed is an angular module (like [ngRoute](https://docs.angularjs.org/api/ngRoute)) you will need to tell angular that our app depends on this new module.
  - Add the module name to the dependency array specified in `src/app/app.module.js`.

#### CSS

- Run `$ bower install <my-css-dependency-name> --save`
  - This will install the dependency into our `lib/` folder and update our bower.json to say that we have a new dependency installed.

- Include the dependency in `src/index.html`.
  - Add a new `<link>` tag to the `<head>` section.
  - Order matters, if library A depends on library B, library A will need to come after library B in the `<head>` section.