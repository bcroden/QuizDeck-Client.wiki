This is an overview of the project structure for quizdeck.

- `src/`: Contains all of the source code for our app. This is anything which will be compiled during our build process.
  - `app/`: Contains all of the js and html used by angular.
    - `directives/`: Contains all of the js and html for each directive in our app and any tests if applicable.
    - `components/`: Contains all of the js and html for each component in our app and any tests if applicable.
    - `routes/`: Contains all of the js and html for each "page" in our app and any tests if applicable.
    - `services/`: Contains all of the js and html for each service in our app and their tests.
    - `app.module.js`: The "main" file for our angular code. This defines our app module and lists our dependencies.
  - `styles/`: Contains all of the sass used to style the site.
    - `components/`: Contains all of the sass used to style an instance of a particular component.
    - `routes/`: Contains all of the sass used to style individual routes.
    - `main.scss`: The root sass file, all global styles and variables should go here. All partial sass files (ones prefixed with an _) in any sub directories will be injected into this file by our build system.
  - `index.html`: The entry point into our app.