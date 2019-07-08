(Since v1.x)

getGroupStoryPost - This method will fetch the group story posts.

## Parameters:

* storyid (Mandatory)
* groupid (Mandatory)
* grouphandle
* postid
* posttype
* page
* pagelimit

## Fetch posts of a group story

Pass the `storyid` and `groupid` to fetch the posts of a group story.

Note! Only PUBLISHED posts will be fetched.

### Example

Fetch posts of a story having id `gsStory1` of a group having id `gsGroup1`.

```php
$groupStoryPostsResult = $GetStorifyObj->getGroupStoryPost(
  $storyid = "gsStory1",
  $groupid = "gsGroup1"
);
```

## Fetch specific post of a group story

Pass `postid` to fetch specific post of a group story.

### Example

Fetch post having id `gsPost1` of a story `gsStory1` of a group `gsGroup1`.

```php
$groupStoryPostsResult = $GetStorifyObj->getGroupStoryPost(
  $storyid = "gsStory1",
  $groupid = "gsGroup1",
  $grouphandle = null,
  $postid = "gsPost1"
);
```


