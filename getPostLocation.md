(Since v1.x)

getPostLocation - This method will fetch the post location of a story.

## Parameters:

* storyid (Mandatory)
* page
* pagelimit

## Fetch post location of a specific story

Pass the `storyid` of the story to this method and it will return the locations of the story posts that are PUBLISHED.

Note! Response will contain latitude and longitude which you can use as per your requirement.

### Example

Fetch the post location of a story having id `gsStory1`.

```php
$storyLocationResult = $GetStorifyObj->getPostLocation(
  $storyid = "gsStory1"
);
```

### Sample response

```JSON
{
  "status": "success",
  "code": 200,
  "success": [
    {
      "latitude": "12.345678",
      "longitude": "98.765427"
    }
  ]
}
```
