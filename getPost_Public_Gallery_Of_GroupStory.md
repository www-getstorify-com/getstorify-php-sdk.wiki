(Since v1.x)

getPost_Public_Gallery_Of_GroupStory - This method will fetch posts from group stories to create gallery.

## Parameters:

* groupid (Mandatory)
* storyid
* story_userid
* postid
* posttype
* storycategory
* page
* pagelimit

## Fetch group story posts

Pass the `groupid` to fetch posts of stories that are shared in the group.

Note! Only PUBLISHED posts of stories that are shared in the PUBLIC group is fetched.

### Example

Fetching posts of stories that are shared in a group having id `gsGroup1`.

```php
$galleryGroupStoryPostsResult = $GetStorifyObj->getPost_Public_Gallery_Of_GroupStory(
  $groupid = "gsGroup1"
);
```

## Fetch posts of a specific story of a group

Pass the `storyid` to fetch posts of a specific story of a group.

### Example

Fetch posts of a story having id `gsStory1` of a group having id `gsGroup1`.

```php
$galleryGroupStoryPostsResult = $GetStorifyObj->getPost_Public_Gallery_Of_GroupStory(
  $groupid = "gsGroup1",
  $storyid = "gsStory1"
);
```
