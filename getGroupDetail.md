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

## Fetch group detail by group handle

Pass the `grouphandle` to fetch the details of a group.

Note! The group must be PUBLIC.

### Example

Fetching the details of a group having handle `gsGHandle`.

Note! You can pass group handle to `groupid` and `grouphandle` parameters and GS (GetStorify) server will fetch the group by handle.

```php
$postResult = $GetStorifyObj->getGroupDetail(
  $groupid = "gsGHandle",
  $grouphandle = "gsGHandle"
);
```

