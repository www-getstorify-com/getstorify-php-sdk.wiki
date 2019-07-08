This is a sample PHP code to help you get started.

### Project structure

```
/myproject
 |
 +-- GetStorify
 |   |
 |   +-- autoload.php
 |   |
 |   +-- GetStorify.php
 |   |
 |   +-- more files and directories
 |
 +-- index.php
```

### Code

The following code is written inside `index.php` file.

```php
<?php
require_once __DIR__ . '/GetStorify/autoload.php';

// Fill in your credentials here.
define('GETSTORIFY_API_SERVICE_AUTH_APPID', 'your_app_id');
define('GETSTORIFY_API_SERVICE_AUTH_USERID', 'your_user_id');
define('GETSTORIFY_API_SERVICE_AUTH_APPTOKEN', 'your_app_token');

// create object
$GetStorifyObj = new \GetStorify\GetStorify(
  GETSTORIFY_API_SERVICE_AUTH_APPID,
  GETSTORIFY_API_SERVICE_AUTH_USERID,
  GETSTORIFY_API_SERVICE_AUTH_APPTOKEN
);

// get access token
$accessTokenResult = $GetStorifyObj->getAccessToken();

if (!isset($accessTokenResult['success'])) {
  die('Failed to get access token.');
}

// get user detail
$userResult = $GetStorifyObj->getUserDetail();

if (isset($userResult['success'])) {

  echo "UserId: {$userResult['success']['userid']}";

} else if (isset($userResult['error'])) {

  echo "Error: {$userResult['message']}";

}
```
