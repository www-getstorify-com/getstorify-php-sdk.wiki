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

## Fetch posts of a story of a group that belonging to a specific user

Pass the `story_userid` to fetch the posts from stories that belongs to a specific user.

Note! Only PUBLISHED posts will be fetched.

### Example

Fetch posts from stories that belongs to a user having id `gsUser1`.

```php
$galleryGroupStoryPostsResult = $GetStorifyObj->getPost_Public_Gallery_Of_GroupStory(
  $groupid = "gsGroup1",
  $storyid = "gsStory1",
  $story_userid = "gsUser1"
);
```

## Fetch specific post of a story of a group

Pass the `postid` to fetch specific post of a story of a group.

### Example

Fetch post having id `gsPost1` that belong to the user `story_userid` and story `gsStory1` and group `gsGroup1`.

```php
$galleryGroupStoryPostsResult = $GetStorifyObj->getPost_Public_Gallery_Of_GroupStory(
  $groupid = "gsGroup1",
  $storyid = "gsStory1",
  $story_userid = "gsUser1",
  $postid = "gsPost1"
);
```



