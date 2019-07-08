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

## Fetch group stories page wise

By default, each page will hold max 10 records. So, page 1 will return first 10 stories of a group. Page 2 will return the next 10 stories and so on.

### Example

Fetching page 1.

```php
$groupStoriesResult = $GetStorifyObj->getGroupStories(
  $groupid = "gsGroup1",
  $storyid = null,
  $page = 1
);
```

## Fetch group stories with page limit

Pre page can have max 10 records. Pass the `pagelimit` to control the total records fetched per page.

### Example

Fetching 5 records per page.

```php
$groupStoriesResult = $GetStorifyObj->getGroupStories(
  $groupid = "gsGroup1",
  $storyid = null,
  $page = 1,
  $pagelimit = 5
);
```
