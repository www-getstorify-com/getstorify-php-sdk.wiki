(Since v1.x)

getGroupStories - This method will fetch the group stories.

## Parameters:

* groupid (Mandatory)
* storyid
* page
* pagelimit

## Fetch stories of a group.

Pass `groupid` to fetch stories of a group.

### Example

Fetch stories of a group having id `gsGroup1`.

```php
$groupStoriesResult = $GetStorifyObj->getGroupStories(
  $groupid = "gsGroup1"
);
```

