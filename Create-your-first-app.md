You can easily create your own applications using AngularJS and PHP . WinWord uses __MVC__ structure for creating applications .

We now want to create the first application using WinWord that displays a `Hello world !` text .

The first step is to define your app properties inside variable `$apps` in file `App.php` .
```php
<?php
    namespace WinWord\App;

    class App {
        public $apps = [
            [
                'name' => 'My First App' ,
                'icon' => 'icons/app.svg' ,
                'slug' => 'myfirstapp'
            ]
        ];
    }
?>
```
Property | Description
---------|------------
name     | Application name
icon     | Application icon path
slug     | Application slug

- Then create a AngularJS controller using CLI application . Run command below :
```sh
composer create-controller -- --js=myfirstapp
```