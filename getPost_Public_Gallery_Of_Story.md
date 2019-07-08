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

If you call the `getPost_Public_Gallery_Of_Story()` without any parameter then it will fetch PUBLISHED posts of PUBLISHED stories and of any type like IMAGE, VIDEO, TEXT, etc.

```php
$galleryStoryPostsResult = $GetStorifyObj->getPost_Public_Gallery_Of_Story();
```






