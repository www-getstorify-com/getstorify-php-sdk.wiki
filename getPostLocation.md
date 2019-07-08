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

## Fetch post location of a story page wise

By default, each page will hold max 10 records. So, page 1 will return first 10 location data. Page 2 will return the next 10 and so on.

### Example

Fetching page 1.

```php
$storyLocationResult = $GetStorifyObj->getPostLocation(
  $storyid = "gsStory1",
  $page = 1
);
```

## Fetch post location of a story with page limit

Pre page can have max 10 records. Pass the `pagelimit` to control the total records fetched per page.

### Example

Fetching 5 records per page.

```php
$storyLocationResult = $GetStorifyObj->getPostLocation(
  $storyid = "gsStory1",
  $page = 1
  $pagelimit = 5
);
```