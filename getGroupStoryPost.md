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

## Fetch posts of a group story by type of the post

Pass the `posttype` to fetch posts of a group story by post type.

Following values can be used for `posttype`.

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

```php
$groupStoryPostsResult = $GetStorifyObj->getGroupStoryPost(
  $storyid = "gsStory1",
  $groupid = "gsGroup1",
  $grouphandle = null,
  $postid = null,
  $posttype = "IMAGE"
);
```

## Fetch posts of a group story page wise

By default, each page will hold max 10 records. So, page 1 will return first 10 posts of a group story. Page 2 will return the next 10 stories and so on.

### Example

Fetching page 1.

```php
$groupStoryPostsResult = $GetStorifyObj->getGroupStoryPost(
  $storyid = "gsStory1",
  $groupid = "gsGroup1",
  $grouphandle = null,
  $postid = null,
  $posttype = null,
  $page = 1
);
```

## Fetch posts of a group story with page limit

Pre page can have max 10 records. Pass the `pagelimit` to control the total records fetched per page.

### Example

Fetching 5 records per page.

```php
$groupStoryPostsResult = $GetStorifyObj->getGroupStoryPost(
  $storyid = "gsStory1",
  $groupid = "gsGroup1",
  $grouphandle = null,
  $postid = null,
  $posttype = null,
  $page = 1,
  $pagelimit = 5
);
```
