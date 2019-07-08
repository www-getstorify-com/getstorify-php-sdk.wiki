(Since v1.x)

getGroupDetail - This method will fetch the group detail.

## Parameters:

* groupid (Mandatory)
* grouphandle

## Fetch group detail

Pass the `groupid` to fetch the details of a group.

Note! The group must be PUBLIC.

### Example

Fetching the details of a group having id `gsGroup1`.

```php
$postResult = $GetStorifyObj->getGroupDetail(
  $groupid = "gsGroup1"
);
```