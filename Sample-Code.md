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

// Replace the credentials with your credentials.
define('GETSTORIFY_API_SERVICE_AUTH_APPID', '123');
define('GETSTORIFY_API_SERVICE_AUTH_USERID', 'gs123');
define('GETSTORIFY_API_SERVICE_AUTH_APPTOKEN', 'abc123def');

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
