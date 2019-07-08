(Since v1.x)

getStory - This will fetch stories of the user.

## Parameters:

* storeid
* storystatusin
* category
* page
* pagelimit

## Fetch stories

Just call the `getStory()` method.

Note! You will get first few stories from your account on getStorify.

### Example

```php
$storyResult = $GetStorifyObj->getStory();
```

## Fetch specific story

Pass the `storyid` to fetch a specific story.

### Example

Fetch story having id `gsStory1`.

```php
$storyResult = $GetStorifyObj->getStory(
  $storyid = "gsStory1"
);
```

## Fetch stories page wise

By default, each `page` will hold max 10 records. So, page 1 will return first 10 stories. Page 2 will return the next 10 stories and so on.

### Example

Fetching page 1.

```php
$storyResult = $GetStorifyObj->getStory(
  $storyid,
  $page = 1
);
```

## Fetch stories with page limit

Pre page can have max 10 records. Pass the `pagelimit` to control the total records fetched per page.

### Example

Fetching 5 records per page.

```php
$storyResult = $GetStorifyObj->getStory(
  $storyid,
  $page = 1,
  $pagelimit = 5
);
```

## Fetch story by story status

Pass the `storystatusin` to fetch stories based on the story status.

The `storystatusin` parameter takes comma separated values.

Following are the allowed values.

* PUBLISHED – to fetch published stories.
* GROUP_STORY – to fetch group stories.

### Example

Fetching stories having story status as PUBLISHED or GROUP_STORY.

```php
$storyResult = $GetStorifyObj->getStory(
  $storyid,
  $page,
  $pagelimit,
  $storystatusin = "PUBLISHED,GROUP_STORY"
);
```

## Fetch stories by category

To fetch stories by categories pass the `category` parameter.

It takes array of category ids.

### Example

Fetching stories having category id 1 or 2 or 3.

```php
$storyResult = $GetStorifyObj->getStory(
  $storyid,
  $page,
  $pagelimit,
  $storystatusin,
  $category = [1, 2, 3]
);
```
