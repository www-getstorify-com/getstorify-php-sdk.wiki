Welcome to the documentation of getStorify PHP SDK API version 1.x.

## Getting Started

Unzip the downloaded PHP SDK zip file and take the SDK directory and put it in your project.

SDK directory name: `GetStorify`

Your project file structure may look like the following after including the GetStorify directory.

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

## Create API Service Credentials

Steps to create API Service credentials.

1. Login to your getStorify account and go to the Settings page.
2. Select API Service from the sidebar and click on CREATE APP button.​
3. Fill in your website details and click the CREATE button to get your app credentials for your website.​
4. When the credential is successfully created, click the MANAGE button to get your credentials values.
5. Copy the User ID, App ID and App Token. These values will be used later when you start working with the SDK.

You are now ready to use the credentials.

## Creating GS object

Let's say we want to use the API methods provided by the SDK in the `index.php` file.

Inside the `index.php` file include the `autoload.php` file from the GetStorify SDK directory.

```php
require_once __DIR__ . '/GetStorify/autoload.php';
```

Create the credentials constants for your UserID, AppID and AppToken.

```php
define('GETSTORIFY_API_SERVICE_AUTH_APPID', '123');
define('GETSTORIFY_API_SERVICE_AUTH_USERID', 'gs123');
define('GETSTORIFY_API_SERVICE_AUTH_APPTOKEN', 'abc123def');
```

Create object of the GetStorify class using your credentials.

```php
// create object
$GetStorifyObj = new \GetStorify\GetStorify(
    GETSTORIFY_API_SERVICE_AUTH_APPID,
    GETSTORIFY_API_SERVICE_AUTH_USERID,
    GETSTORIFY_API_SERVICE_AUTH_APPTOKEN
);
```

Get the access token.

```php
$accessTokenResult = $GetStorifyObj->getAccessToken();
```

On success, you will get the following response.

```JSON
{
  "status": "success",
  "code": 200,
  "success": {
    "appid": "123",
    "userid": "gs123",
    "domain": "https://example.com",
    "accesstoken": "abcdef1234567890fedcba"
  }
}
```

The `accesstoken` sent by the server will be used to make API requests.

## Response

On success the GS (GetStorify) server will send the following response.

```
{
  "status": "success",
  "code": 200,
  "success": SUCCESS_DATA
}
```

On error the GS server will send the following response.

```
{
  "status": "error",
  "code": ERROR_CODE,
  "message": ERROR_MESSAGE,
  "error": ERROR_DATA
}
```

## Error: No match found

If you are trying to fetch data that is not present then you will get the following error message.

```JSON
{
  "status": "error",
  "code": 60002,
  "message": "No match found",
  "error": "No match found"
}
```

Note! If you request for a story by id that does not exists then you will get the above error.

## Error: Access Token expired

If access token is expired then you will get the following error.

```JSON
{
  "status": "error",
  "code": 403,
  "message": "Access Token expired",
  "error": "Forbidden"
}
```
