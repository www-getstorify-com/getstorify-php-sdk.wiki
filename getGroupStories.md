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

## Fetch story of a group by id

Pass the `storyid` to fetch specific story of a group.

### Example

Fetch story having id `gsStory1` of a group having id `gsGroup1`.

```php
$groupStoriesResult = $GetStorifyObj->getGroupStories(
  $groupid = "gsGroup1",
  $storyid = "gsStory1"
);
```




