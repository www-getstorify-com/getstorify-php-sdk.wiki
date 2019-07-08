(Since v1.x)

getGroupStories_PrevNextStories - This method will fetch the previous-next stories for a given group story.

## Parameters:

* groupid (Mandatory)
* storyid (Mandatory)

## Fetch prev-next stories for a given group story

Pass the `groupid` and `storyid` to fetch the previous and next stories for a given group story.

### Example

Fetch previous next stories for a given story having id `gsStory1` of group having id `gsGroup1`.

```php
$groupStoriesResult = $GetStorifyObj->getGroupStories_PrevNextStories(
  $groupid = "gsGroup1",
  $storyid = "gsStory1"
);
```

### Sample response

```JSON
{
  "status": "success",
  "code": 200,
  "success": {
    "prev": {
      "storyid": "gsStory101",
      "userid": "gsUser1",
      "storytitle": "New story"
    },
    "next": {
      "storyid": "gsStory201",
      "userid": "gsUser1",
      "storytitle": "Another story"
    }
  }
}
```