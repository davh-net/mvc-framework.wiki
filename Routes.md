Routes are pathways from the entry point of your application to the end content to display to the user.

## Creating your First Route

To keep things organised, let's create a file called `routes.php` to hold all the routes for our application. You can always split them up into multiple files if you have a lot later, but for now as this is the first route, the one file will be fine.

Inside the routes.php file, use the `route` class at the top.

```php
// Use the route class from the framework.
use davh_net\mvc_framework\route;
```

Add a route to the router with the first parameter being the method, second parameter being the path (leave blank to use root of application, or define your own without leading or trailing slash), then a closure containing an echo statement with some text to output to the user.

```php
// Create and add a route to the router with some text to output.
$router->add( new route( 'GET', '', function() {
	echo "Hello World!";
} ) );
```

Inside the init.php file, after you have retrieved the router instance from the app class, require_once the file you just created (using the __DIR__ constant here will help get the path right as it gets the full path to the current directory where the init.php file resides).

```php
// Require once the routes file.
require_once __DIR__ . '/routes.php';
```

Congratulations, your first route has been created!

### Test It

Upload the files to the server or run them in local server to see if everything works as expected.

**Expected Result:** the text defined in the echo statement inside the route's closure function should be displayed in the browser.

## Create Additional Routes

Most of the work has now been done, and hopefully the test was successful for you and you were able to see the result you expected, but having just one route isn't much fun. Let's add more!!!

### The About Route

Create a route for an about page to learn more about the site or app.

Inside the routes.php file, add another route to the router as follows. Note that the second parameter has now changed to `about`, and the echo now contains different text. You can make both of these as you wish, or just copy from below.

```php
// The About Route
$router->add( new route( 'GET', 'about', function() {
	echo "This is the about route!";
} ) );
```

### Test It

Upload your changes to the remote or local server, then in your browser go to the web address where the app is hosted but instead of accessing the path from the previous route, put a slash then the path you set as the second parameter above.

**Expected Result:** the text defined in the echo statement inside the route's closure function should be displayed in the browser.

Test the previous route again to make sure it still works and is as you set previously.

Did everything work as expected? Congratulations, you have just created routes for your application!

### Additional Task

Using what you have learned here, create some more routes for your application/website as practice, and test them all to make sure they all work as expected.