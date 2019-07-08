(Since v1.x)

getGroupMembers - This method will fetch the public details of the members of a particular group.

## Parameters:

* groupid (Mandatory)
* memberid
* membertype
* firstname
* lastname
* page
* pagelimit

## Fetch members of a group

Pass the `groupid` to fetch the members of a group.

### Example

Fetch members of a group having id `gsGroup1`.

```php
$groupMembersResult = $GetStorifyObj->getGroupMembers(
  $groupid = "gsGroup1"
);
```

## Fetch group member by id

Pass the `memberid` to fetch specific member of a group.

### Example

Fetch member having id `gsGMember1` of a group having id `gsGroup1`.

```php
$groupMembersResult = $GetStorifyObj->getGroupMembers(
  $groupid = "gsGroup1",
  $memberid = "gsGMember1`
);
```

