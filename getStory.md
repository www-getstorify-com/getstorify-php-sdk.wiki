(Since v1.x)

getStory - This will fetch stories of the user.

### Parameters:

* storeid
* storystatusin
* category
* page
* pagelimit

### Fetch specific story

Pass the `storyid` to fetch a specific story.

#### Example

Fetch story having id `gsStory1`.

```php
$storyResult = $GetStorifyObj->getStory(
  $storyid = "gsStory1"
);
```

