# Groups API Documentation

The **Groups API** allows you to manage groups in VRChat—create, update, delete groups, manage group members, roles, announcements, galleries, and more.

---

## Index

1. [`searchGroups`](#1-searchgroups) - Search for groups by query.
2. [`createGroup`](#2-creategroup) - Create a new group.
3. [`getGroupByID`](#3-getgroupbyid) - Get detailed information about a specific group.
4. [`updateGroup`](#4-updategroup) - Update information about a specific group.
5. [`deleteGroup`](#5-deletegroup) - Delete a group.
6. [`getGroupPosts`](#6-getgroupposts) - Retrieve posts from a group.
7. [`createGroupPost`](#7-creategrouppost) - Create a new post in a group.
8. [`deleteGroupPost`](#8-deletegrouppost) - Delete a post from a group.
9. [`getGroupAuditLogs`](#9-getgroupauditlogs) - Retrieve audit logs for a group.
10. [`getGroupBans`](#10-getgroupbans) - Get a list of banned users in a group.
11. [`banGroupMember`](#11-bangroupmember) - Ban a user from a group.
12. [`unbanGroupMember`](#12-unbangroupmember) - Unban a user from a group.
13. [`createGroupGallery`](#13-creategroupgallery) - Create a new gallery in a group.
14. [`getGroupGalleryImages`](#14-getgroupgalleryimages) - Get images from a group gallery.
15. [`updateGroupGallery`](#15-updategroupgallery) - Update a group gallery.
16. [`deleteGroupGallery`](#16-deletegroupgallery) - Delete a group gallery.
17. [`addGroupGalleryImage`](#17-addgroupgalleryimage) - Add an image to a group gallery.
18. [`deleteGroupGalleryImage`](#18-deletegroupgalleryimage) - Delete an image from a group gallery.
19. [`getGroupInvitesSent`](#19-getgroupinvitessent) - Get sent group invites.
20. [`inviteUserToGroup`](#20-inviteusertogroup) - Invite a user to a group.
21. [`deleteUserInvite`](#21-deleteuserinvite) - Delete a group invite sent to a user.
22. [`joinGroup`](#22-joingroup) - Join a group.
23. [`leaveGroup`](#23-leavegroup) - Leave a group.
24. [`listGroupMembers`](#24-listgroupmembers) - List members of a group.
25. [`getGroupMember`](#25-getgroupmember) - Get information about a group member.
26. [`updateGroupMember`](#26-updategroupmember) - Update a group member's information.
27. [`kickGroupMember`](#27-kickgroupmember) - Kick a member from a group.
28. [`addRoleToGroupMember`](#28-addroletogroupmember) - Add a role to a group member.
29. [`removeRoleFromGroupMember`](#29-removerolefromgroupmember) - Remove a role from a group member.
30. [`listGroupPermissions`](#30-listgrouppermissions) - List possible permissions for a group.
31. [`getGroupJoinRequests`](#31-getgroupjoinrequests) - Get join requests for a group.
32. [`cancelGroupJoinRequest`](#32-cancelgroupjoinrequest) - Cancel a join request to a group.
33. [`respondGroupJoinRequest`](#33-respondgroupjoinrequest) - Respond to a group join request.
34. [`getGroupRoles`](#34-getgrouproles) - Get roles in a group.
35. [`createGroupRole`](#35-creategrouprole) - Create a new role in a group.
36. [`updateGroupRole`](#36-updategrouprole) - Update a role in a group.
37. [`deleteGroupRole`](#37-deletegrouprole) - Delete a role from a group.
38. [`getGroupInstances`](#38-getgroupinstances) - Get instances of a group.
39. [`editGroupPost`](#39-editgrouppost) - Edit a group post.

---

## Endpoints

### 1. `searchGroups`

<details>
<summary>Search for groups by query.</summary>

#### Purpose

Search for groups by name or shortcode.

#### Method Signature

```typescript
searchGroups(options: {
  n?: number;
  offset?: number;
  query: string;
}): Promise<LimitedGroup[]>
```

#### Parameters

- **`options`** (object):

  - **`query`** (string, required):  
    The search query, which can be a group name or shortcode.

  - **`n`** (number, optional):  
    Number of results to return (1-100). Default is `10`.

  - **`offset`** (number, optional):  
    Offset from the first result. Must be 0 or greater.

#### Returns

- **`Promise<LimitedGroup[]>`**: A promise that resolves to an array of limited group objects.

#### Example Usage

```typescript
// Example: Search for groups with the name "Explorers"
const groups = await vrchatApi.groupsApi.searchGroups({
  query: 'Explorers',
  n: 20,
});
console.log(groups);
```

</details>

---

### 2. `createGroup`

<details>
<summary>Create a new group.</summary>

#### Purpose

Create a new group. **Note:** You must have a VRChat Plus (VRC+) subscription to use this method.

#### Method Signature

```typescript
createGroup(options: {
  name: string;
  shortCode: string;
  roleTemplate: 'default' | 'managedFree' | 'managedInvite' | 'managedRequest';
  description?: string;
  joinState?: 'open' | 'invite' | 'request' | 'closed';
  iconId?: string;
  bannerId?: string;
  privacy?: 'default' | 'private';
}): Promise<Group>
```

#### Parameters

- **`options`** (object):

  - **`name`** (string, required):  
    Name of the group (3-64 characters).

  - **`shortCode`** (string, required):  
    Short code for the group (3-6 characters).

  - **`roleTemplate`** (string, required):  
    Role template for the group. Options: `'default'`, `'managedFree'`, `'managedInvite'`, `'managedRequest'`.

  - **`description`** (string, optional):  
    Description of the group (0-250 characters).

  - **`joinState`** (string, optional):  
    How users can join the group. Options: `'open'`, `'invite'`, `'request'`, `'closed'`. Default is `'open'`.

  - **`iconId`** (string, optional):  
    Icon file ID for the group.

  - **`bannerId`** (string, optional):  
    Banner file ID for the group.

  - **`privacy`** (string, optional):  
    Privacy setting of the group. Options: `'default'`, `'private'`. Default is `'default'`.

#### Returns

- **`Promise<Group>`**: A promise that resolves to the created group object.

#### Example Usage

```typescript
// Example: Create a new group
const newGroup = await vrchatApi.groupsApi.createGroup({
  name: 'Adventurers Guild',
  shortCode: 'ADV',
  roleTemplate: 'managedFree',
  description: 'A group for adventurers.',
  joinState: 'open',
});
console.log(newGroup);
```

</details>

---

### 3. `getGroupByID`

<details>
<summary>Get detailed information about a specific group.</summary>

#### Purpose

Retrieve detailed information about a group by its ID.

#### Method Signature

```typescript
getGroupByID(options: {
  groupId: string;
  includeRoles?: boolean;
}): Promise<Group>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required):  
    The ID of the group to retrieve.

  - **`includeRoles`** (boolean, optional):  
    Whether to include role information. Default is `false`.

#### Returns

- **`Promise<Group>`**: A promise that resolves to the group object.

#### Example Usage

```typescript
// Example: Get information about a specific group
const groupId = 'grp_12345678-1234-1234-1234-1234567890ab';
const groupInfo = await vrchatApi.groupsApi.getGroupByID({ groupId, includeRoles: true });
console.log(groupInfo);
```

</details>

---

### 4. `updateGroup`

<details>
<summary>Update information about a specific group.</summary>

#### Purpose

Update details of a group such as name, description, join state, and more.

#### Method Signature

```typescript
updateGroup(options: {
  groupId: string;
  name?: string;
  shortCode?: string;
  description?: string;
  joinState?: 'open' | 'invite' | 'request' | 'closed';
  iconId?: string;
  bannerId?: string;
  languages?: string[];
  links?: string[];
  rules?: string;
  tags?: string[];
}): Promise<Group>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required):  
    The ID of the group to update.

  - **Other optional fields**:

    - **`name`** (string, optional):  
      New name for the group (3-64 characters).

    - **`shortCode`** (string, optional):  
      New short code (3-6 characters).

    - **`description`** (string, optional):  
      New description (0-250 characters).

    - **`joinState`** (string, optional):  
      New join state (`'open'`, `'invite'`, `'request'`, `'closed'`).

    - **`iconId`** (string, optional):  
      New icon file ID.

    - **`bannerId`** (string, optional):  
      New banner file ID.

    - **`languages`** (string[], optional):  
      Language tags (up to 3).

    - **`links`** (string[], optional):  
      Links associated with the group (up to 3).

    - **`rules`** (string, optional):  
      Group rules (0-2048 characters).

    - **`tags`** (string[], optional):  
      Tags for the group.

#### Returns

- **`Promise<Group>`**: A promise that resolves to the updated group object.

#### Example Usage

```typescript
// Example: Update a group's description and tags
const updatedGroup = await vrchatApi.groupsApi.updateGroup({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  description: 'An updated description.',
  tags: ['gaming', 'community'],
});
console.log(updatedGroup);
```

</details>

---

### 5. `deleteGroup`

<details>
<summary>Delete a group.</summary>

#### Purpose

Delete a group. **Warning:** This action is irreversible.

#### Method Signature

```typescript
deleteGroup(options: { groupId: string }): Promise<RequestSuccess>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required):  
    The ID of the group to delete.

#### Returns

- **`Promise<RequestSuccess>`**: A promise that resolves to a success object.

#### Example Usage

```typescript
// Example: Delete a group
const response = await vrchatApi.groupsApi.deleteGroup({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
});
console.log(response);
```

</details>

---

### 6. `getGroupPosts`

<details>
<summary>Retrieve posts from a group.</summary>

#### Purpose

Get posts made in a group. If no posts are made, it returns an object with the total posts and an empty array.

#### Method Signature

```typescript
getGroupPosts(options: {
  groupId: string;
  n?: number;
  offset?: number;
  publicOnly?: boolean;
}): Promise<{ total: number; posts: GroupPost[] }>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required):  
    The ID of the group.

  - **`n`** (number, optional):  
    Number of posts to retrieve.

  - **`offset`** (number, optional):  
    Offset from the first post.

  - **`publicOnly`** (boolean, optional):  
    Whether to retrieve only public posts. Default is `false`.

#### Returns

- **`Promise<{ total: number; posts: GroupPost[] }>`**: A promise that resolves to an object containing total posts and an array of posts.

#### Example Usage

```typescript
// Example: Get recent posts from a group
const groupPosts = await vrchatApi.groupsApi.getGroupPosts({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  n: 10,
});
console.log(groupPosts);
```

</details>

---

### 7. `createGroupPost`

<details>
<summary>Create a new post in a group.</summary>

#### Purpose

Create a new post within a group.

#### Method Signature

```typescript
createGroupPost(options: {
  groupId: string;
  title: string;
  content: string;
  visibility: 'group' | 'public';
  imageId?: string;
  sendNotification?: boolean;
  roleIds?: string[];
}): Promise<GroupPost>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required):  
    The ID of the group.

  - **`title`** (string, required):  
    Title of the post (min 1 character).

  - **`content`** (string, required):  
    Content of the post (min 1 character).

  - **`visibility`** (string, required):  
    Visibility of the post. Options: `'group'` (members only), `'public'` (everyone).

  - **`imageId`** (string, optional):  
    Image file ID to attach.

  - **`sendNotification`** (boolean, optional):  
    Whether to send a notification. Default is `true`.

  - **`roleIds`** (string[], optional):  
    Role IDs that can view the post. Ignored if visibility is `'public'`.

#### Returns

- **`Promise<GroupPost>`**: A promise that resolves to the created post object.

#### Example Usage

```typescript
// Example: Create a new group post
const newPost = await vrchatApi.groupsApi.createGroupPost({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  title: 'Welcome to the Group!',
  content: 'Hello everyone, welcome to our group.',
  visibility: 'group',
  sendNotification: true,
});
console.log(newPost);
```

</details>

---

### 8. `deleteGroupPost`

<details>
<summary>Delete a post from a group.</summary>

#### Purpose

Delete a post from a group.

#### Method Signature

```typescript
deleteGroupPost(options: {
  groupId: string;
  postId: string;
}): Promise<RequestSuccess>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required):  
    The ID of the group.

  - **`postId`** (string, required):  
    The ID of the post to delete.

#### Returns

- **`Promise<RequestSuccess>`**: A promise that resolves to a success object.

#### Example Usage

```typescript
// Example: Delete a group post
const response = await vrchatApi.groupsApi.deleteGroupPost({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  postId: 'post_12345678-1234-1234-1234-1234567890ab',
});
console.log(response);
```

</details>

---

### 9. `getGroupAuditLogs`

<details>
<summary>Retrieve audit logs for a group.</summary>

#### Purpose

Retrieve the audit logs for administrative actions taken within a group.

#### Method Signature

```typescript
getGroupAuditLogs(options: {
  groupId: string;
  n?: number;
  offset?: number;
  startDate?: string;
  endDate?: string;
}): Promise<GroupAudit>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required):  
    The ID of the group.

  - **`n`** (number, optional):  
    Number of logs to retrieve (1-100).

  - **`offset`** (number, optional):  
    Offset from the first log.

  - **`startDate`** (string, optional):  
    Start date for logs (ISO 8601 format).

  - **`endDate`** (string, optional):  
    End date for logs (ISO 8601 format).

#### Returns

- **`Promise<GroupAudit>`**: A promise that resolves to an object containing audit logs.

#### Example Usage

```typescript
// Example: Get audit logs for a group
const auditLogs = await vrchatApi.groupsApi.getGroupAuditLogs({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  n: 50,
});
console.log(auditLogs);
```

</details>

---

### 10. `getGroupBans`

<details>
<summary>Get a list of banned users in a group.</summary>

#### Purpose

Retrieve a list of users who have been banned from a group.

#### Method Signature

```typescript
getGroupBans(options: {
  groupId: string;
  n?: number;
  offset?: number;
}): Promise<GroupMember[]>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required):  
    The ID of the group.

  - **`n`** (number, optional):  
    Number of banned users to retrieve (1-100).

  - **`offset`** (number, optional):  
    Offset from the first banned user.

#### Returns

- **`Promise<GroupMember[]>`**: A promise that resolves to an array of banned group members.

#### Example Usage

```typescript
// Example: Get list of banned users in a group
const bannedUsers = await vrchatApi.groupsApi.getGroupBans({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  n: 20,
});
console.log(bannedUsers);
```

</details>

---

### 11. `banGroupMember`

<details>
<summary>Ban a user from a group.</summary>

#### Purpose

Ban a user from the specified group.

#### Method Signature

```typescript
banGroupMember(options: {
  groupId: string;
  userId: string;
}): Promise<GroupMember>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required):  
    The ID of the group.

  - **`userId`** (string, required):  
    The ID of the user to ban.

#### Returns

- **`Promise<GroupMember>`**: A promise that resolves to the banned group member object.

#### Example Usage

```typescript
// Example: Ban a user from a group
const bannedMember = await vrchatApi.groupsApi.banGroupMember({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  userId: 'usr_abcdef12-3456-7890-abcd-ef1234567890',
});
console.log(bannedMember);
```

</details>

---

### 12. `unbanGroupMember`

<details>
<summary>Unban a user from a group.</summary>

#### Purpose

Remove a ban from a user in the specified group.

#### Method Signature

```typescript
unbanGroupMember(options: {
  groupId: string;
  userId: string;
}): Promise<GroupMember>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required):  
    The ID of the group.

  - **`userId`** (string, required):  
    The ID of the user to unban.

#### Returns

- **`Promise<GroupMember>`**: A promise that resolves to the unbanned group member object.

#### Example Usage

```typescript
// Example: Unban a user from a group
const unbannedMember = await vrchatApi.groupsApi.unbanGroupMember({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  userId: 'usr_abcdef12-3456-7890-abcd-ef1234567890',
});
console.log(unbannedMember);
```

</details>

---

### 13. `createGroupGallery`

<details>
<summary>Create a new gallery in a group.</summary>

#### Purpose

Create a gallery within a group for sharing images.

#### Method Signature

```typescript
createGroupGallery(options: {
  groupId: string;
  name: string;
  description?: string;
  membersOnly?: boolean;
  roleIdsToView?: string[];
  roleIdsToSubmit?: string[];
  roleIdsToAutoApprove?: string[];
  roleIdsToManage?: string[];
}): Promise<GroupGallery>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required):  
    The ID of the group.

  - **`name`** (string, required):  
    Name of the gallery (min 1 character).

  - **`description`** (string, optional):  
    Description of the gallery.

  - **`membersOnly`** (boolean, optional):  
    Whether the gallery is members-only. Default is `false`.

  - **`roleIdsToView`** (string[], optional):  
    Role IDs that can view the gallery.

  - **`roleIdsToSubmit`** (string[], optional):  
    Role IDs that can submit to the gallery.

  - **`roleIdsToAutoApprove`** (string[], optional):  
    Role IDs that can auto-approve submissions.

  - **`roleIdsToManage`** (string[], optional):  
    Role IDs that can manage the gallery.

#### Returns

- **`Promise<GroupGallery>`**: A promise that resolves to the created gallery object.

#### Example Usage

```typescript
// Example: Create a new gallery in a group
const newGallery = await vrchatApi.groupsApi.createGroupGallery({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  name: 'Event Photos',
  description: 'Photos from group events.',
  membersOnly: true,
});
console.log(newGallery);
```

</details>

---

### 14. `getGroupGalleryImages`

<details>
<summary>Get images from a group gallery.</summary>

#### Purpose

Retrieve images from a specified gallery within a group.

#### Method Signature

```typescript
getGroupGalleryImages(options: {
  groupId: string;
  groupGalleryId: string;
  n?: number;
  offset?: number;
  approved?: boolean;
}): Promise<GroupGalleryImage[]>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required):  
    The ID of the group.

  - **`groupGalleryId`** (string, required):  
    The ID of the gallery.

  - **`n`** (number, optional):  
    Number of images to retrieve (1-100).

  - **`offset`** (number, optional):  
    Offset from the first image.

  - **`approved`** (boolean, optional):  
    Whether to include only approved images. Default is `true`.

#### Returns

- **`Promise<GroupGalleryImage[]>`**: A promise that resolves to an array of gallery images.

#### Example Usage

```typescript
// Example: Get images from a group gallery
const galleryImages = await vrchatApi.groupsApi.getGroupGalleryImages({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  groupGalleryId: 'gal_12345678-1234-1234-1234-1234567890ab',
  n: 10,
});
console.log(galleryImages);
```

</details>

---

### 15. `updateGroupGallery`

<details>
<summary>Update a group gallery.</summary>

#### Purpose

Update details of a group gallery such as name, description, and permissions.

#### Method Signature

```typescript
updateGroupGallery(options: {
  groupId: string;
  groupGalleryId: string;
  name?: string;
  description?: string;
  membersOnly?: boolean;
  roleIdsToView?: string[];
  roleIdsToSubmit?: string[];
  roleIdsToAutoApprove?: string[];
  roleIdsToManage?: string[];
}): Promise<GroupGallery>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required)

  - **`groupGalleryId`** (string, required)

  - **Other optional fields**:

    - **`name`** (string, optional)

    - **`description`** (string, optional)

    - **`membersOnly`** (boolean, optional)

    - **`roleIdsToView`** (string[], optional)

    - **`roleIdsToSubmit`** (string[], optional)

    - **`roleIdsToAutoApprove`** (string[], optional)

    - **`roleIdsToManage`** (string[], optional)

#### Returns

- **`Promise<GroupGallery>`**: A promise that resolves to the updated gallery object.

#### Example Usage

```typescript
// Example: Update a group gallery
const updatedGallery = await vrchatApi.groupsApi.updateGroupGallery({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  groupGalleryId: 'gal_12345678-1234-1234-1234-1234567890ab',
  description: 'Updated gallery description.',
});
console.log(updatedGallery);
```

</details>

---

### 16. `deleteGroupGallery`

<details>
<summary>Delete a group gallery.</summary>

#### Purpose

Delete a gallery from a group.

#### Method Signature

```typescript
deleteGroupGallery(options: {
  groupId: string;
  groupGalleryId: string;
}): Promise<RequestSuccess>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required)

  - **`groupGalleryId`** (string, required)

#### Returns

- **`Promise<RequestSuccess>`**: A promise that resolves to a success object.

#### Example Usage

```typescript
// Example: Delete a group gallery
const response = await vrchatApi.groupsApi.deleteGroupGallery({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  groupGalleryId: 'gal_12345678-1234-1234-1234-1234567890ab',
});
console.log(response);
```

</details>

---

### 17. `addGroupGalleryImage`

<details>
<summary>Add an image to a group gallery.</summary>

#### Purpose

Add an image to a specified gallery in a group.

#### Method Signature

```typescript
addGroupGalleryImage(options: {
  groupId: string;
  groupGalleryId: string;
  fileId: string;
}): Promise<GroupGalleryImage>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required)

  - **`groupGalleryId`** (string, required)

  - **`fileId`** (string, required):  
    The file ID of the image to add.

#### Returns

- **`Promise<GroupGalleryImage>`**: A promise that resolves to the added gallery image object.

#### Example Usage

```typescript
// Example: Add an image to a group gallery
const newImage = await vrchatApi.groupsApi.addGroupGalleryImage({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  groupGalleryId: 'gal_12345678-1234-1234-1234-1234567890ab',
  fileId: 'file_abcdef12-3456-7890-abcd-ef1234567890',
});
console.log(newImage);
```

</details>

---

### 18. `deleteGroupGalleryImage`

<details>
<summary>Delete an image from a group gallery.</summary>

#### Purpose

Remove an image from a group gallery.

#### Method Signature

```typescript
deleteGroupGalleryImage(options: {
  groupId: string;
  groupGalleryId: string;
  groupGalleryImageId: string;
}): Promise<RequestSuccess>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required)

  - **`groupGalleryId`** (string, required)

  - **`groupGalleryImageId`** (string, required)

#### Returns

- **`Promise<RequestSuccess>`**: A promise that resolves to a success object.

#### Example Usage

```typescript
// Example: Delete an image from a group gallery
const response = await vrchatApi.groupsApi.deleteGroupGalleryImage({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  groupGalleryId: 'gal_12345678-1234-1234-1234-1234567890ab',
  groupGalleryImageId: 'img_abcdef12-3456-7890-abcd-ef1234567890',
});
console.log(response);
```

</details>

---

### 19. `getGroupInvitesSent`

<details>
<summary>Get sent group invites.</summary>

#### Purpose

Retrieve a list of users who have been invited to join the group.

#### Method Signature

```typescript
getGroupInvitesSent(options: { groupId: string }): Promise<GroupMember[]>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required)

#### Returns

- **`Promise<GroupMember[]>`**: A promise that resolves to an array of group members who have been invited.

#### Example Usage

```typescript
// Example: Get sent group invites
const invites = await vrchatApi.groupsApi.getGroupInvitesSent({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
});
console.log(invites);
```

</details>

---

### 20. `inviteUserToGroup`

<details>
<summary>Invite a user to a group.</summary>

#### Purpose

Send an invitation to a user to join a group.

#### Method Signature

```typescript
inviteUserToGroup(options: {
  groupId: string;
  userId: string;
  confirmOverrideBlock?: boolean;
}): Promise<boolean>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required)

  - **`userId`** (string, required)

  - **`confirmOverrideBlock`** (boolean, optional):  
    Whether to override a block if the user is blocking you.

#### Returns

- **`Promise<boolean>`**: A promise that resolves to `true` if the invitation was sent successfully.

#### Example Usage

```typescript
// Example: Invite a user to a group
const success = await vrchatApi.groupsApi.inviteUserToGroup({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  userId: 'usr_abcdef12-3456-7890-abcd-ef1234567890',
});
console.log(success); // true
```

</details>

---

### 21. `deleteUserInvite`

<details>
<summary>Delete a group invite sent to a user.</summary>

#### Purpose

Cancel an invitation sent to a user.

#### Method Signature

```typescript
deleteUserInvite(options: {
  groupId: string;
  userId: string;
}): Promise<boolean>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required)

  - **`userId`** (string, required)

#### Returns

- **`Promise<boolean>`**: A promise that resolves to `true` if the invitation was canceled successfully.

#### Example Usage

```typescript
// Example: Delete a user invite
const success = await vrchatApi.groupsApi.deleteUserInvite({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  userId: 'usr_abcdef12-3456-7890-abcd-ef1234567890',
});
console.log(success); // true
```

</details>

---

### 22. `joinGroup`

<details>
<summary>Join a group.</summary>

#### Purpose

Request to join a group or accept an invitation.

#### Method Signature

```typescript
joinGroup(options: { groupId: string }): Promise<GroupMember[]>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required)

#### Returns

- **`Promise<GroupMember[]>`**: A promise that resolves to an array of group members (usually includes your own member object).

#### Example Usage

```typescript
// Example: Join a group
const members = await vrchatApi.groupsApi.joinGroup({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
});
console.log(members);
```

</details>

---

### 23. `leaveGroup`

<details>
<summary>Leave a group.</summary>

#### Purpose

Leave the specified group.

#### Method Signature

```typescript
leaveGroup(options: { groupId: string }): Promise<boolean>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required)

#### Returns

- **`Promise<boolean>`**: A promise that resolves to `true` if you left the group successfully.

#### Example Usage

```typescript
// Example: Leave a group
const success = await vrchatApi.groupsApi.leaveGroup({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
});
console.log(success); // true
```

</details>

---

### 24. `listGroupMembers`

<details>
<summary>List members of a group.</summary>

#### Purpose

Retrieve a list of members in a group.

#### Method Signature

```typescript
listGroupMembers(options: {
  groupId: string;
  n?: number;
  offset?: number;
  sort?: 'joinedAt:asc' | 'joinedAt:desc';
  roleId?: string;
}): Promise<GroupMember[]>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required)

  - **`n`** (number, optional):  
    Number of members to retrieve (1-100). Default is `60`.

  - **`offset`** (number, optional)

  - **`sort`** (string, optional):  
    Sorting order. Options: `'joinedAt:asc'`, `'joinedAt:desc'`.

  - **`roleId`** (string, optional):  
    Filtering group members that have a specific Group Role, by Group Role ID.

#### Returns

- **`Promise<GroupMember[]>`**: A promise that resolves to an array of group members.

#### Example Usage

```typescript
// Example: List members of a group
const members = await vrchatApi.groupsApi.listGroupMembers({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  n: 50,
  sort: 'joinedAt:desc',
});
console.log(members);
```

</details>

---

### 25. `getGroupMember`

<details>
<summary>Get information about a group member.</summary>

#### Purpose

Retrieve detailed information about a specific member of a group.

#### Method Signature

```typescript
getGroupMember(options: {
  groupId: string;
  userId: string;
}): Promise<GroupMember>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required)

  - **`userId`** (string, required)

#### Returns

- **`Promise<GroupMember>`**: A promise that resolves to the group member object.

#### Example Usage

```typescript
// Example: Get information about a group member
const memberInfo = await vrchatApi.groupsApi.getGroupMember({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  userId: 'usr_abcdef12-3456-7890-abcd-ef1234567890',
});
console.log(memberInfo);
```

</details>

---

### 26. `updateGroupMember`

<details>
<summary>Update a group member's information.</summary>

#### Purpose

Update settings for a group member, such as visibility or subscription status.

#### Method Signature

```typescript
updateGroupMember(options: {
  groupId: string;
  userId: string;
  visibility?: 'visible' | 'hidden' | 'friends';
  isSubscribedToAnnouncements?: boolean;
  managerNotes?: string;
}): Promise<GroupMemberLimitedUser>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required)

  - **`userId`** (string, required)

  - **Other optional fields**:

    - **`visibility`** (string, optional)

    - **`isSubscribedToAnnouncements`** (boolean, optional)

    - **`managerNotes`** (string, optional)

#### Returns

- **`Promise<GroupMemberLimitedUser>`**: A promise that resolves to the limited user information.

#### Example Usage

```typescript
// Example: Update a group member's visibility
const updatedMember = await vrchatApi.groupsApi.updateGroupMember({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  userId: 'usr_abcdef12-3456-7890-abcd-ef1234567890',
  visibility: 'friends',
});
console.log(updatedMember);
```

</details>

---

### 27. `kickGroupMember`

<details>
<summary>Kick a member from a group.</summary>

#### Purpose

Remove a member from the group.

#### Method Signature

```typescript
kickGroupMember(options: {
  groupId: string;
  userId: string;
}): Promise<boolean>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required)

  - **`userId`** (string, required)

#### Returns

- **`Promise<boolean>`**: A promise that resolves to `true` if the member was kicked successfully.

#### Example Usage

```typescript
// Example: Kick a member from a group
const success = await vrchatApi.groupsApi.kickGroupMember({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  userId: 'usr_abcdef12-3456-7890-abcd-ef1234567890',
});
console.log(success); // true
```

</details>

---

### 28. `addRoleToGroupMember`

<details>
<summary>Add a role to a group member.</summary>

#### Purpose

Assign a role to a group member.

#### Method Signature

```typescript
addRoleToGroupMember(options: {
  groupId: string;
  userId: string;
  groupRoleId: string;
}): Promise<string[]>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required)

  - **`userId`** (string, required)

  - **`groupRoleId`** (string, required)

#### Returns

- **`Promise<string[]>`**: A promise that resolves to an array of role IDs assigned to the user.

#### Example Usage

```typescript
// Example: Add a role to a group member
const roles = await vrchatApi.groupsApi.addRoleToGroupMember({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  userId: 'usr_abcdef12-3456-7890-abcd-ef1234567890',
  groupRoleId: 'role_12345678-1234-1234-1234-1234567890ab',
});
console.log(roles);
```

</details>

---

### 29. `removeRoleFromGroupMember`

<details>
<summary>Remove a role from a group member.</summary>

#### Purpose

Remove a role assignment from a group member.

#### Method Signature

```typescript
removeRoleFromGroupMember(options: {
  groupId: string;
  userId: string;
  groupRoleId: string;
}): Promise<string[]>
```

#### Parameters

- **`options`** (object):

  - **Same as in `addRoleToGroupMember`**

#### Returns

- **`Promise<string[]>`**: A promise that resolves to the updated array of role IDs assigned to the user.

#### Example Usage

```typescript
// Example: Remove a role from a group member
const roles = await vrchatApi.groupsApi.removeRoleFromGroupMember({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  userId: 'usr_abcdef12-3456-7890-abcd-ef1234567890',
  groupRoleId: 'role_12345678-1234-1234-1234-1234567890ab',
});
console.log(roles);
```

</details>

---

### 30. `listGroupPermissions`

<details>
<summary>List possible permissions for a group.</summary>

#### Purpose

Retrieve a list of all available permissions that can be assigned within a group.

#### Method Signature

```typescript
listGroupPermissions(options: {
  groupId: string;
}): Promise<GroupPermission[]>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required)

#### Returns

- **`Promise<GroupPermission[]>`**: A promise that resolves to an array of group permissions.

#### Example Usage

```typescript
// Example: List group permissions
const permissions = await vrchatApi.groupsApi.listGroupPermissions({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
});
console.log(permissions);
```

</details>

---

### 31. `getGroupJoinRequests`

<details>
<summary>Get join requests for a group.</summary>

#### Purpose

Retrieve a list of users who have requested to join the group.

#### Method Signature

```typescript
getGroupJoinRequests(options: {
  groupId: string;
}): Promise<GroupMember[]>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required)

#### Returns

- **`Promise<GroupMember[]>`**: A promise that resolves to an array of group members who have requested to join.

#### Example Usage

```typescript
// Example: Get group join requests
const requests = await vrchatApi.groupsApi.getGroupJoinRequests({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
});
console.log(requests);
```

</details>

---

### 32. `cancelGroupJoinRequest`

<details>
<summary>Cancel a join request to a group.</summary>

#### Purpose

Cancel a pending join request to a group.

#### Method Signature

```typescript
cancelGroupJoinRequest(options: {
  groupId: string;
}): Promise<boolean>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required)

#### Returns

- **`Promise<boolean>`**: A promise that resolves to `true` if the request was canceled successfully.

#### Example Usage

```typescript
// Example: Cancel a join request
const success = await vrchatApi.groupsApi.cancelGroupJoinRequest({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
});
console.log(success); // true
```

</details>

---

### 33. `respondGroupJoinRequest`

<details>
<summary>Respond to a group join request.</summary>

#### Purpose

Accept or decline a user's request to join the group.

#### Method Signature

```typescript
respondGroupJoinRequest(options: {
  groupId: string;
  userId: string;
  action: 'accept' | 'deny';
}): Promise<boolean>
```

#### Parameters

- **`options`** (object):

  - **`groupId`**, **`userId`** (string, required)

  - **`action`** (string, required):  
    Action to take. Options: `'accept'`, `'deny'`.

#### Returns

- **`Promise<boolean>`**: A promise that resolves to `true` if the action was successful.

#### Example Usage

```typescript
// Example: Accept a user's join request
const success = await vrchatApi.groupsApi.respondGroupJoinRequest({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  userId: 'usr_abcdef12-3456-7890-abcd-ef1234567890',
  action: 'accept',
});
console.log(success); // true
```

</details>

---

### 34. `getGroupRoles`

<details>
<summary>Get roles in a group.</summary>

#### Purpose

Retrieve all roles defined within a group.

#### Method Signature

```typescript
getGroupRoles(options: {
  groupId: string;
}): Promise<GroupRole[]>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required)

#### Returns

- **`Promise<GroupRole[]>`**: A promise that resolves to an array of group roles.

#### Example Usage

```typescript
// Example: Get roles in a group
const roles = await vrchatApi.groupsApi.getGroupRoles({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
});
console.log(roles);
```

</details>

---

### 35. `createGroupRole`

<details>
<summary>Create a new role in a group.</summary>

#### Purpose

Add a new role to the group with specified permissions.

#### Method Signature

```typescript
createGroupRole(options: {
  groupId: string;
  name: string;
  description?: string;
  isSelfAssignable?: boolean;
  permissions?: GroupPermissionEnum[];
}): Promise<GroupRole>
```

#### Parameters

- **`options`** (object):

  - **`groupId`**, **`name`** (string, required)

  - **Other optional fields**:

    - **`description`** (string, optional)

    - **`isSelfAssignable`** (boolean, optional)

    - **`permissions`** (array of `GroupPermissionEnum`, optional)

#### Returns

- **`Promise<GroupRole>`**: A promise that resolves to the created role object.

#### Example Usage

```typescript
// Example: Create a new role
const newRole = await vrchatApi.groupsApi.createGroupRole({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  name: 'Event Organizer',
  description: 'Organizes events for the group.',
  permissions: ['group-instance-create', 'group-announcement-manage'],
});
console.log(newRole);
```

</details>

---

### 36. `updateGroupRole`

<details>
<summary>Update a role in a group.</summary>

#### Purpose

Modify an existing role's properties within a group.

#### Method Signature

```typescript
updateGroupRole(options: {
  groupId: string;
  groupRoleId: string;
  name?: string;
  description?: string;
  isSelfAssignable?: boolean;
  permissions?: GroupPermissionEnum[];
  order?: number;
}): Promise<GroupRole[]>
```

#### Parameters

- **`options`** (object):

  - **`groupId`**, **`groupRoleId`** (string, required)

  - **Other optional fields**:

    - **`name`**, **`description`**, **`isSelfAssignable`**, **`permissions`**, **`order`**

#### Returns

- **`Promise<GroupRole[]>`**: A promise that resolves to an array of updated group roles.

#### Example Usage

```typescript
// Example: Update a group role
const updatedRoles = await vrchatApi.groupsApi.updateGroupRole({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  groupRoleId: 'role_12345678-1234-1234-1234-1234567890ab',
  name: 'Senior Member',
  permissions: ['group-instance-join'],
});
console.log(updatedRoles);
```

</details>

---

### 37. `deleteGroupRole`

<details>
<summary>Delete a role from a group.</summary>

#### Purpose

Remove a role from the group.

#### Method Signature

```typescript
deleteGroupRole(options: {
  groupId: string;
  groupRoleId: string;
}): Promise<GroupRole[]>
```

#### Parameters

- **`options`** (object):

  - **`groupId`**, **`groupRoleId`** (string, required)

#### Returns

- **`Promise<GroupRole[]>`**: A promise that resolves to an array of remaining group roles.

#### Example Usage

```typescript
// Example: Delete a group role
const remainingRoles = await vrchatApi.groupsApi.deleteGroupRole({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  groupRoleId: 'role_12345678-1234-1234-1234-1234567890ab',
});
console.log(remainingRoles);
```

</details>

---

### 38. `getGroupInstances`

<details>
<summary>Get instances of a group.</summary>

#### Purpose

Retrieve a list of active instances associated with a group.

#### Method Signature

```typescript
getGroupInstances(options: {
  groupId: string;
}): Promise<GroupInstance[]>
```

#### Parameters

- **`options`** (object):

  - **`groupId`** (string, required)

#### Returns

- **`Promise<GroupInstance[]>`**: A promise that resolves to an array of group instances.

#### Example Usage

```typescript
// Example: Get group instances
const instances = await vrchatApi.groupsApi.getGroupInstances({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
});
console.log(instances);
```

</details>

---

### 39. `editGroupPost`

<details>
<summary>Edit a group post.</summary>

#### Purpose

Modify an existing post within a group.

#### Method Signature

```typescript
editGroupPost(options: {
  groupId: string;
  notificationId: string;
  title?: string;
  text?: string;
  imageId?: string;
  sendNotification?: boolean;
  roleIds?: string[];
  visibility?: 'group' | 'public';
}): Promise<GroupPost>
```

#### Parameters

- **`options`** (object):

  - **`groupId`**, **`notificationId`** (string, required)

  - **Other optional fields**:

    - **`title`**, **`text`**, **`imageId`**, **`sendNotification`**, **`roleIds`**, **`visibility`**

#### Returns

- **`Promise<GroupPost>`**: A promise that resolves to the edited post.

#### Example Usage

```typescript
// Example: Edit a group post
const editedPost = await vrchatApi.groupsApi.editGroupPost({
  groupId: 'grp_12345678-1234-1234-1234-1234567890ab',
  notificationId: 'post_12345678-1234-1234-1234-1234567890ab',
  title: 'Updated Title',
  text: 'Updated content.',
});
console.log(editedPost);
```

</details>

---

**Note:** Some methods may require the user to have specific permissions or roles within the group. Ensure you have the necessary permissions before attempting to use these methods.

Please replace placeholder IDs like `'grp_12345678-1234-1234-1234-1234567890ab'` with actual IDs as needed.

---

# Additional Notes

- **VRC+ Subscription:** Creating groups requires a VRChat Plus subscription.
- **Deprecated Methods:** The `getGroupAnnouncement`, `createGroupAnnouncement`, and `deleteGroupAnnouncement` endpoints are deprecated and may be removed in future updates.
- **Permissions:** Managing roles, kicking members, and other administrative actions require appropriate permissions within the group.
- **Group Privacy:** Groups can be set to different privacy levels (`'default'` or `'private'`), affecting visibility and member interactions.

---

# End of Documentation

# Short Summary

### **Endpoints:**

  1. `searchGroups`: Search for groups by query.
  2. `createGroup`: Create a new group (VRC+ required).
  3. `getGroupByID`: Get detailed information about a specific group.
  4. `updateGroup`: Update information about a specific group.
  5. `deleteGroup`: Delete a group.
  6. `getGroupPosts`: Retrieve posts from a group.
  7. `createGroupPost`: Create a new post in a group.
  8. `deleteGroupPost`: Delete a post from a group.
  9. `getGroupAuditLogs`: Retrieve audit logs for a group.
  10. `getGroupBans`: Get a list of banned users in a group.
  11. `banGroupMember`: Ban a user from a group.
  12. `unbanGroupMember`: Unban a user from a group.
  13. `createGroupGallery`: Create a new gallery in a group.
  14. `getGroupGalleryImages`: Get images from a group gallery.
  15. `updateGroupGallery`: Update a group gallery.
  16. `deleteGroupGallery`: Delete a group gallery.
  17. `addGroupGalleryImage`: Add an image to a group gallery.
  18. `deleteGroupGalleryImage`: Delete an image from a group gallery.
  19. `getGroupInvitesSent`: Get sent group invites.
  20. `inviteUserToGroup`: Invite a user to a group.
  21. `deleteUserInvite`: Delete a group invite sent to a user.
  22. `joinGroup`: Join a group.
  23. `leaveGroup`: Leave a group.
  24. `listGroupMembers`: List members of a group.
  25. `getGroupMember`: Get information about a group member.
  26. `updateGroupMember`: Update a group member's information.
  27. `kickGroupMember`: Kick a member from a group.
  28. `addRoleToGroupMember`: Add a role to a group member.
  29. `removeRoleFromGroupMember`: Remove a role from a group member.
  30. `listGroupPermissions`: List possible permissions for a group.
  31. `getGroupJoinRequests`: Get join requests for a group.
  32. `cancelGroupJoinRequest`: Cancel a join request to a group.
  33. `respondGroupJoinRequest`: Respond to a group join request.
  34. `getGroupRoles`: Get roles in a group.
  35. `createGroupRole`: Create a new role in a group.
  36. `updateGroupRole`: Update a role in a group.
  37. `deleteGroupRole`: Delete a role from a group.
  38. `getGroupInstances`: Get instances of a group.
  39. `editGroupPost`: Edit a group post.

---