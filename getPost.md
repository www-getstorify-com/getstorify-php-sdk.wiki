(Since v1.x)

getPost - This method will fetch the posts of a story.

## Parameters:

* storyid (Mandatory)
* postid
* page
* pagelimit

## Fetch posts of a story

Pass the `storyid` to fetch the posts of a story.

Note! Only PUBLISHED posts are fetched.

### Example

Fetch the posts of story having id `gsStory1`.

```php
$postResult = $GetStorifyObj->getPost(
  $storyid = "gsStory1"
);
```

## Fetch specific post of a story

Pass the `postid` to fetch specific post of a story.

### Example

Fetch the post having id `gsPost1` of a story having id `gsStory1`.

```php
$postResult = $GetStorifyObj->getPost(
  $storyid = "gsStory1",
  $postid = "gsPost1"
);
```

## Fetch story posts page wise

By default, each page will hold max 10 records. So, page 1 will return first 10 posts of a story. Page 2 will return the next 10 posts of a story and so on.

### Example

Fetching page 1.

```php
$postResult = $GetStorifyObj->getPost(
  $storyid,
  $postid,
  $page = 1
);
```

## Fetch story posts with page limit

Pre page can have max 10 records. Pass the `pagelimit` to control the total records fetched per page.

### Example

Fetching 5 records per page.

```php
$postResult = $GetStorifyObj->getPost(
  $storyid,
  $postid,
  $page = 1,
  $pagelimit = 5
);
```
