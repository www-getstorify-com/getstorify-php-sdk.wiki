(Since v1.x)

getPost - This method will fetch the posts of a story.

## Parameters:

* storyid (Mandatory)
* postid
* page
* pagelimit

## Fetch all posts of a story

Pass the `storyid` to fetch the posts of a specific story.

### Example: Fetch the posts of story having id `gsStory1`.

```php
$postResult = $GetStorifyObj->getPost(
  $storyid = "gsStory1"
);
```


