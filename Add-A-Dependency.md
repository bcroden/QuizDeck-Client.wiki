### Front End

Our front-end dependencies are managed by [Bower](http://bower.io/). To add a new front-end dependency you will need bower installed.

Open a terminal and type `$ npm install bower -g` to install it globally.

Let's say we want to use [jQuery](https://jquery.com/).

- Run `$ bower install jQuery --save`
  - This will install jQuery into our `lib/` folder and update our bower.json to say that we have a new dependency installed.

- Update `src/index.html`.
  - Add your new dependency to the `<head>` tag in our `index.html`.

    ```
    <script src="/lib/jQuery/dist/jquery.min.js"></script>
    <!-- Other JS Libraries -->
    ```
  - Be sure that your libraries are loaded in the correct order. For example `angular-route` depends on `angular`. So `angular` must be loaded first.

- Update `karma.conf.js`.
  - Our test environment will need to be updated to include the new dependency also.
  - Add a new entry in the `files:` section of the `karma.conf.js` specifying the path to the new dependency.

- (Optional) Update Angular dependency list.
  - If the library you installed is an angular module (like [ngRoute](https://docs.angularjs.org/api/ngRoute)) you will need to tell angular that our app depends on this new module.
  - Add the module name to the dependency array specified in `src/app/app.module.js`.