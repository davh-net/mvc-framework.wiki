Thank you for showing an interest in this MVC Framework!

Installation is easy. Download the code as a ZIP file. Extract to your working directory in a folder that is not web accessible (I like to use a folder called "private", but that is just my personal preference).

Create a PHP file that will act as the initialisation file within your private folder/directory. (e.g. init.php)

```php
// Use the main framework app class.
use davh_net\mvc_framework\app;

// Create instance of the app class.
$app = new app();

// Fetch the router instance from the app.
$router = $app->get_router();

// Create a variable to act as the path for the current request. Use whatever you want here.
$path = isset( $_GET['path'] ) ? $_GET['path'] : "";

// Tell the router to route the request based on the provided request method and the path specified above, and execute.
$router->route( $_SERVER['REQUEST_METHOD'], $path )->execute();
```

Lastly, go into your web accessible folder (e.g. public) and create an index.php file and require_once the autoload file from the framework, and the above init file.

Congratulations, you have just finished installing and setting up the framework!