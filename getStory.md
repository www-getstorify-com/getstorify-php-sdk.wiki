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

### Fetch stories page wise

By default, each `page` will hold max 10 records. So, page 1 will return first 10 stories. Page 2 will return the next 10 stories and so on.

#### Example: Fetching page 1.

```php
$storyResult = $GetStorifyObj->getStory(
  $storyid,
  $page = 1
);
```

### Fetch stories with page limit

Pre page can have max 10 records. Pass the `pagelimit` to control the total records fetched per page.

#### Example: Fetching 5 records per page.

```php
$storyResult = $GetStorifyObj->getStory(
  $storyid,
  $page = 1,
  $pagelimit = 5
);
```

