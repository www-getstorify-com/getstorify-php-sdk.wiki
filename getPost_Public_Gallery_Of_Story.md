(Since v1.x)

getPost_Public_Gallery_Of_Story - This method will fetch the story posts to create gallery.

## Parameters:

* storyid
* story_userid
* postid
* posttype
* page
* pagelimit

## Fetch posts

If you call the `getPost_Public_Gallery_Of_Story()` without any parameter then it will fetch all your PUBLISHED posts of PUBLISHED stories and of any type like IMAGE, VIDEO, TEXT, etc.

```php
$galleryStoryPostsResult = $GetStorifyObj->getPost_Public_Gallery_Of_Story();
```

## Fetch posts of a story

Pass the `storyid` to fetch posts of a given story that belongs to you.

### Example

Fetch posts of story having id `gsStory1`.

Note! This will fetch all types of posts.

```php
$galleryStoryPostsResult = $GetStorifyObj->getPost_Public_Gallery_Of_Story(
  $storyid = "gsStory1"
);
```

## Fetch posts of a story belonging to other users

Pass the `story_userid` to fetch the posts from stories that belongs to other users.

Note! Only PUBLISHED posts from PUBLISHED stories will be fetched.

### Example

Fetch story posts that belong to user `gsUser1`.

```php
$galleryStoryPostsResult = $GetStorifyObj->getPost_Public_Gallery_Of_Story(
  $storyid = null,
  $story_userid = "gsUser1"
);
```

## Fetch specific post of a story

Pass the `postid` to fetch specific post of a story.

### Example

Fetch post having id `gsPost1` that belong to the user `story_userid` and story `gsStory1`.

```php
$galleryStoryPostsResult = $GetStorifyObj->getPost_Public_Gallery_Of_Story(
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
$galleryStoryPostsResult = $GetStorifyObj->getPost_Public_Gallery_Of_Story(
  $storyid = null,
  $story_userid = null,
  $postid = null,
  $posttype = "IMAGE"
);
```
