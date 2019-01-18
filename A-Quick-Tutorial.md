This tutorial will help you to understand the basics of the JSONFile class and how to work with.

Creating an instance is the first step. Consider we want to open `composer.json` file in the current directory:

```php
// Requiring the autoload here
// require __DIR__ . "/vendor/autoload.php";

use MAChitgarha\Component\JSONFile;

$jsonFile = new JSONFile(__DIR__ . "/composer.json");
```

Good, everything is ready. You can now make operations using `JSON` class methods. For more information, see the `JSON`'s GitHub wiki [here](https://github.com/MAChitgarha/JSON/wiki).

For example, let's change the name and type of our app:

```php
$jsonFile->set("name", "you/cool-app");
$jsonFile->set("type", "special-type");
```

Now, we're in the last step, saving the file:

```php
$jsonFile->save();
```

Done! You have updated your `composer.json` file in your app. You can do a lot more with JSONFile class.