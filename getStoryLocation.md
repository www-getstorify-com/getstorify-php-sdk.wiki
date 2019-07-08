(Since v1.x)

getStoryLocation - This method will fetch the story locations.

## Parameters:

* storyid (Mandatory)
* page
* pagelimit

## Fetch locations of a specific story

Pass the `storyid` of the story to this method and it will return the locations of the story.

Note! The location data will contain latitude and longitude which you can use as per your requirement.

### Example

Fetch the locations of story having id `gsStory1`.

```php
$storyLocationResult = $GetStorifyObj->getStoryLocation(
  $storyid = "gsStory1"
);
```

### Sample response

```JSON
{
  "status": "success",
  "code": 200,
  "success": {
    "userid": "gsUser1",
    "storyid": "gsStory1",
    "locationdata": [
      {
        "latitude": "12.38568592",
        "longitude": "98.80543518",
        "timestamp": "1508095050",
        "id": "12321"
      }
    ]
  }
}
```

## Fetch story locations page wise

By default, each page will hold max 10 records. So, page 1 will return first 10 location data of a story. Page 2 will return the next 10 and so on.

### Example

Fetching page 1.

```php
$storyLocationResult = $GetStorifyObj->getStoryLocation(
  $storyid = "gsStory1",
  $page = 1
);
```

## Fetch story locations with page limit

Pre page can have max 10 records. Pass the `pagelimit` to control the total records fetched per page.

### Example

Fetching 5 records per page.

```php
$storyLocationResult = $GetStorifyObj->getStoryLocation(
  $storyid = "gsStory1",
  $page = 1,
  $pagelimit = 5
);
```

