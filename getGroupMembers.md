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

## Fetch group members by membership type

Pass `membertype` to fetch members based on membership type.

Note! `membertype` can take the following values

* CREATOR
* ADMIN
* MEMBER
* GUEST

### Example

Fetch all ADMIN of a group having id `gsGroup1`.

```php
$groupMembersResult = $GetStorifyObj->getGroupMembers(
  $groupid = "gsGroup1",
  $memberid = null,
  $membertype = "ADMIN"
);
```

## Fetch group members by first name

Pass the `firstname` to fetch group members by their first name.

### Example

Fetch all members having first name `John` of a group having id `gsGroup1`.

```php
$groupMembersResult = $GetStorifyObj->getGroupMembers(
  $groupid = "gsGroup1",
  $memberid = null,
  $membertype = null,
  $firstname = "John"
);
```

## Fetch group members by last name

Pass the `lastname` to fetch group members by their last name.

### Example

Fetch all members having last name `Doe` of a group having id `gsGroup1`.

```php
$groupMembersResult = $GetStorifyObj->getGroupMembers(
  $groupid = "gsGroup1",
  $memberid = null,
  $membertype = null,
  $firstname = null,
  $lastname = "Doe"
);
```

## Fetch group members page wise

By default, each page will hold max 10 records. So, page 1 will return first 10 members of a group. Page 2 will return the next 10 stories and so on.

### Example

Fetching page 1.

```php
$groupMembersResult = $GetStorifyObj->getGroupMembers(
  $groupid = "gsGroup1",
  $memberid = null,
  $membertype = null,
  $firstname = null,
  $lastname = null,
  $page = 1
);
```

## Fetch group members with page limit

Pre page can have max 10 records. Pass the `pagelimit` to control the total records fetched per page.

### Example

Fetching 5 records per page.

```php
$groupMembersResult = $GetStorifyObj->getGroupMembers(
  $groupid = "gsGroup1",
  $memberid = null,
  $membertype = null,
  $firstname = null,
  $lastname = null,
  $page = 1,
  $pagelimit = 5
);
```
