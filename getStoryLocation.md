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


