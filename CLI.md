WinWord uses __npm scripts__ and __composer scripts__ for CLI application .

### Compiling and bundling assets
- For compiling and bundling assets , run command below :
```sh
$ npm run webpackCompile
```
Or
```sh
$ node_modules/.bin/webpack --config=node_modules/laravel-mix/setup/webpack.config.js
```
- For watching files for changes run command below :
```sh
$ npm run webpackWatch
```
Or
```sh
$ node_modules/.bin/webpack --config=node_modules/laravel-mix/setup/webpack.config.js --watch
```

### Controllers
- For creating AngularJS Controller use following command :
```sh
composer create-controller -- --js=ControllerName
```
- For creating PHP Controller use following command :
```sh
composer create-controller -- --php=ControllerName
```
