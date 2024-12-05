# Notifications API Documentation

The **Notifications API** allows you to interact with notifications within VRChat. This includes retrieving your notifications, accepting friend requests, marking notifications as read, deleting notifications, clearing all notifications, and responding to specific notifications.

---

## Index

1. [`listNotifications`](#1-listnotifications) - Retrieve your notifications.
2. [`acceptFriendRequest`](#2-acceptfriendrequest) - Accept a friend request.
3. [`markNotificationAsRead`](#3-marknotificationasread) - Mark a notification as read.
4. [`deleteNotification`](#4-deletenotification) - Delete a notification.
5. [`clearAllNotifications`](#5-clearallnotifications) - Clear all notifications.
6. [`respondToNotification`](#6-respondtonotification) - Respond to a notification.

---

## Endpoints

### 1. `listNotifications`

<details>
<summary>Retrieve your notifications.</summary>

#### Purpose

Retrieve a list of your current notifications, with options to filter by type, control pagination, and include hidden notifications.

#### Method Signature

```typescript
listNotifications(options: {
  type: 'all' | NotificationType;
  n?: number;
  after?: string;
  offset?: number;
  hidden?: boolean;
}): Promise<Notification[]>
```

#### Parameters

- **`options`** (object):

  - **`type`** (string, required):  
    The type of notifications to retrieve. Options include `'all'` or specific notification types like `'friendRequest'`, `'invite'`, etc.

  - **`n`** (number, optional):  
    The number of notifications to retrieve. Must be between `1` and `100`.

  - **`after`** (string, optional):  
    A timestamp or special keyword like `'five_minutes_ago'` to retrieve notifications after that time.

  - **`offset`** (number, optional):  
    The number of records to offset from the start. Must be `0` or greater.

  - **`hidden`** (boolean, optional):  
    If `true`, includes hidden notifications in the results.

#### Returns

- **`Promise<Notification[]>`**: A promise that resolves to an array of notification objects.

#### Example Usage

```typescript
// Example: Retrieve all notifications
const notifications = await vrchatApi.notificationsApi.listNotifications({
  type: 'all',
  n: 50,
});
console.log(notifications);

// Example: Retrieve friend request notifications
const friendRequests = await vrchatApi.notificationsApi.listNotifications({
  type: 'friendRequest',
  n: 10,
});
console.log(friendRequests);
```

</details>

---

### 2. `acceptFriendRequest`

<details>
<summary>Accept a friend request.</summary>

#### Purpose

Accept a friend request by providing the notification ID of the friend request. Friend request notifications can be found using `listNotifications` filtered by type `'friendRequest'`.

#### Method Signature

```typescript
acceptFriendRequest(options: {
  notificationId: string;
}): Promise<RequestSuccess>
```

#### Parameters

- **`options`** (object):

  - **`notificationId`** (string, required):  
    The ID of the friend request notification to accept.

#### Returns

- **`Promise<RequestSuccess>`**: A promise that resolves to an object indicating the operation was successful.

#### Example Usage

```typescript
// Example: Accept a friend request
const response = await vrchatApi.notificationsApi.acceptFriendRequest({
  notificationId: 'notif_abcdef12-3456-7890-abcd-ef1234567890',
});
console.log(response); // { success: true }
```

</details>

---

### 3. `markNotificationAsRead`

<details>
<summary>Mark a notification as read.</summary>

#### Purpose

Mark a specific notification as read by its notification ID.

#### Method Signature

```typescript
markNotificationAsRead(options: {
  notificationId: string;
}): Promise<Notification>
```

#### Parameters

- **`options`** (object):

  - **`notificationId`** (string, required):  
    The ID of the notification to mark as read.

#### Returns

- **`Promise<Notification>`**: A promise that resolves to the updated notification object.

#### Example Usage

```typescript
// Example: Mark a notification as read
const updatedNotification = await vrchatApi.notificationsApi.markNotificationAsRead({
  notificationId: 'notif_abcdef12-3456-7890-abcd-ef1234567890',
});
console.log(updatedNotification);
```

</details>

---

### 4. `deleteNotification`

<details>
<summary>Delete a notification.</summary>

#### Purpose

Delete a specific notification by its notification ID.

#### Method Signature

```typescript
deleteNotification(options: {
  notificationId: string;
}): Promise<Notification>
```

#### Parameters

- **`options`** (object):

  - **`notificationId`** (string, required):  
    The ID of the notification to delete.

#### Returns

- **`Promise<Notification>`**: A promise that resolves to the deleted notification object.

#### Example Usage

```typescript
// Example: Delete a notification
const deletedNotification = await vrchatApi.notificationsApi.deleteNotification({
  notificationId: 'notif_abcdef12-3456-7890-abcd-ef1234567890',
});
console.log(deletedNotification);
```

</details>

---

### 5. `clearAllNotifications`

<details>
<summary>Clear all notifications.</summary>

#### Purpose

Delete all notifications from your account.

#### Method Signature

```typescript
clearAllNotifications(): Promise<RequestSuccess>
```

#### Parameters

- **No parameters**

#### Returns

- **`Promise<RequestSuccess>`**: A promise that resolves to an object indicating the operation was successful.

#### Example Usage

```typescript
// Example: Clear all notifications
const response = await vrchatApi.notificationsApi.clearAllNotifications();
console.log(response); // { success: true }
```

</details>

---

### 6. `respondToNotification`

<details>
<summary>Respond to a notification.</summary>

#### Purpose

Respond to a specific notification, such as group invitations or other actionable notifications. The response can include additional data like a group ID or user ID.

#### Method Signature

```typescript
respondToNotification(options: {
  notificationId: string;
  responseType: 'Accept' | 'Reject' | 'Block';
  groupId?: string;
  userId?: string;
}): Promise<string>
```

#### Parameters

- **`options`** (object):

  - **`notificationId`** (string, required):  
    The ID of the notification to respond to.

  - **`responseType`** (string, required):  
    The type of response. Valid values are `'Accept'`, `'Reject'`, or `'Block'`.

  - **`groupId`** (string, optional):  
    The group ID associated with the response, if applicable.

  - **`userId`** (string, optional):  
    The user ID associated with the response, if applicable.

#### Returns

- **`Promise<string>`**: A promise that resolves to a message indicating the result of the response.

#### Example Usage

```typescript
// Example: Accept a group invitation notification
const responseMessage = await vrchatApi.notificationsApi.respondToNotification({
  notificationId: 'notif_abcdef12-3456-7890-abcd-ef1234567890',
  responseType: 'Accept',
  groupId: 'grp_abcdef12-3456-7890-abcd-ef1234567890',
});
console.log(responseMessage);

// Example: Reject a notification
const rejectResponse = await vrchatApi.notificationsApi.respondToNotification({
  notificationId: 'notif_abcdef12-3456-7890-abcd-ef1234567890',
  responseType: 'Reject',
});
console.log(rejectResponse);
```

</details>

---

## Additional Types and Enums

### NotificationType Enum

```typescript
enum NotificationType {
  FriendRequest = 'friendRequest',
  Invite = 'invite',
  InviteResponse = 'inviteResponse',
  RequestInvite = 'requestInvite',
  Message = 'message',
  RequestInviteResponse = 'requestInviteResponse',
  Votekick = 'votetokick',
}
```

### Notification Object Structure

```typescript
type Notification = {
  id: string; // NotificationIdType
  senderUserId: string; // UserIdType
  senderUsername?: string; // Deprecated
  type: NotificationType;
  message: string;
  details: string; // Additional details, may require parsing
  receiverUserId?: string; // UserIdType
  seen?: boolean;
  created_at: string;
};
```

### RequestSuccess Type

```typescript
type RequestSuccess = {
  success: boolean;
};
```

---

### **Endpoints:**

1. `listNotifications` - Retrieve your notifications.
2. `acceptFriendRequest` - Accept a friend request.
3. `markNotificationAsRead` - Mark a notification as read.
4. `deleteNotification` - Delete a notification.
5. `clearAllNotifications` - Clear all notifications.
6. `respondToNotification` - Respond to a notification.

---