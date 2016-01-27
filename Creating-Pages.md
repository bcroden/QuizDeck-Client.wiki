Let's say we want to create a new page at https://quizdeck.herokuapp.com/example

- Create a new folder in `src/app/routes/` called `example/`.

- In that new folder create a new html file called `example.html`.
  - This will contain the html template for this page.
  - It's contents should be something like this:

    ```
    <div class="example">
        This is an example page!
    </div>
    ```
  - All page templates should be wrapped in a `<div>`. That `<div>` should have a class attached that corresponds to the name of the page, in this case: example.

- Now create a new javascript file called `example.controller.js`.
  - This will contain all of the javascript code which controls this page.
  - It's contents should be:

    ```
    (function() {
        'use strict';
        
        angular
            .module('app')
            .controller('exampleController', ExampleController);

        function ExampleController() {
            // your js here
        }
    })();
    ```

- Now create a new javascript file called `example.route.js`.
  - This will tie the template to the controller and bind it to the specified url path.
  - It's contents should be:

    ```
    (function() {
        'use strict';
        
        angular
            .module('app')
            .config(config);

        function config($routeProvider) {
            $routeProvider.when('/example', {
                controller: 'exampleController',
                controllerAs: 'example',
                templateUrl: 'app/routes/example/example.html'
            });
        }
    })();
    ```
  - This does several things.
    - We register a new route to `$routeProvider` for `/example`. Whenever someone visits https://quizdeck.herokuapp.com/example the `<ng-view>` in `index.html` will contain the contents of `example.html`.
    - `controller:` specifies which controller to bind to this view.
    - `controllerAs:` specifies the alias for this controller in our template.
    - `templateUrl:` specifies the route to the html file containing the template for this route.

- Now create a new partial sass file in `src/styles/routes` called `_example.scss`
  - This will contain all of the css style rules for this page.
  - It should contain:

    ```
    .example {
        /* your sass here */
    }
    ```

All of this code will get compiled, minified, and bundled into `app.min.js` and `app.min.css` in our `public/` folder for use on our production site.