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


