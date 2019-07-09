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

## Fetch posts by post type

Pass the `posttype` value to fetch posts by their post type.

The `posttype` parameter can take the following values.

* IMAGE
* IMAGE_GIF
* TEXT
* VIDEO
* AUDIO
* LOCATION
* SOCIAL_YOUTUBE
* SOCIAL_TWITTER
* SOCIAL_INSTAGRAM
* SOCIAL_URL
* HASHTAG
* DOCUMENT_TEXT
* DOCUMENT_PDF
* DOCUMENT_DOC
* DOCUMENT_DOCX
* DOCUMENT_PPT
* DOCUMENT_PPTX
* DOCUMENT_XLS
* DOCUMENT_XLSX

### Example

Fetch all IMAGE posts.

```php
$galleryGroupStoryPostsResult = $GetStorifyObj->getPost_Public_Gallery_Of_GroupStory(
  $groupid = "gsGroup1",
  $storyid = null,
  $story_userid = null,
  $postid = null,
  $posttype = "IMAGE"
);
```

## Fetch posts page wise

By default, each page will hold max 10 records. So, page 1 will return first 10 posts. Page 2 will return the next 10 stories and so on.

### Example

Fetching page 1.

```php
$galleryGroupStoryPostsResult = $GetStorifyObj->getPost_Public_Gallery_Of_GroupStory(
  $groupid = "gsGroup1",
  $storyid = null,
  $story_userid = null,
  $postid = null,
  $posttype = "IMAGE",
  $page = 1
);
```

## Fetch posts with page limit

Pre page can have max 10 records. Pass the pagelimit to control the total records fetched per page.

### Example

Fetching 5 records per page.

```php
$galleryGroupStoryPostsResult = $GetStorifyObj->getPost_Public_Gallery_Of_GroupStory(
  $groupid = "gsGroup1",
  $storyid = null,
  $story_userid = null,
  $postid = null,
  $posttype = "IMAGE",
  $page = 1,
  $pagelimit = 5
);
```

## Fetch posts by story category

Pass the `storycategory` to fetch posts of stories that have the categories.

Note! The `storycategory` parameter will take an array of ids like [1,2,3].

### Example

Fetch posts of stories that have story category ids 1 or 2 or 3.

```php
$galleryGroupStoryPostsResult = $GetStorifyObj->getPost_Public_Gallery_Of_GroupStory(
  $groupid = "gsGroup1",
  $storyid = null,
  $story_userid = null,
  $postid = null,
  $posttype = "IMAGE",
  $page = 1,
  $pagelimit = 5,
  $storycategory = [1,2,3]
);
```
