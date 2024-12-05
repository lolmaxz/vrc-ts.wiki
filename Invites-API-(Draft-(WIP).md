# Invites API Documentation

The **Invites API** allows you to manage invites within VRChat. This includes sending invites to other users, inviting yourself to instances, requesting invites, responding to invite requests, and managing invite messages.

---

## Index

1. [`inviteUser`](#1-inviteuser) - Send an invite to a user.
2. [`inviteMyselfToInstance`](#2-invitemyselftoinstance) - Invite yourself to an instance.
3. [`requestInvite`](#3-requestinvite) - Request an invite from a user.
4. [`respondInvite`](#4-respondinvite) - Respond to an invite request.
5. [`listInviteMessages`](#5-listinvitemessages) - List your invite messages.
6. [`getInviteMessage`](#6-getinvitemessage) - Get a specific invite message.
7. [`updateInviteMessage`](#7-updateinvitemessage) - Update an invite message.
8. [`resetInviteMessage`](#8-resetinvitemessage) - Reset an invite message to default.

---

## Endpoints

### 1. `inviteUser`

<details>
<summary>Send an invite to a user.</summary>

#### Purpose

Send an invite to another user to join you in a specific instance. This creates a notification of type `invite` for the recipient.

#### Method Signature

```typescript
inviteUser(options: {
  userId: string;
  instanceId: string;
  messageSlot?: number; // Defaults to 1
}): Promise<SentNotification>
```

#### Parameters

- **`options`** (object):

  - **`userId`** (string, required):  
    The user ID of the recipient. This must not be your own user ID.

  - **`instanceId`** (string, required):  
    The instance ID of the instance you are inviting the user to.

  - **`messageSlot`** (number, optional):  
    The slot number of the invite message to use. Valid values are between 1 and 11. Defaults to 1.

#### Returns

- **`Promise<SentNotification>`**: A promise that resolves to the sent notification object.

#### Example Usage

```typescript
// Example: Send an invite to a user
const inviteNotification = await vrchatApi.invitesApi.inviteUser({
  userId: 'usr_abcdef12-3456-7890-abcd-ef1234567890',
  instanceId: 'wrld_abcdef12-3456-7890-abcd-ef1234567890:12345~hidden(usr_abcdef12-3456-7890-abcd-ef1234567890)',
  messageSlot: 2,
});
console.log(inviteNotification);
```

</details>

---

### 2. `inviteMyselfToInstance`

<details>
<summary>Invite yourself to an instance.</summary>

#### Purpose

Send an invite to yourself to join a specific instance. This is useful when you need to join an instance where you do not have direct access.

#### Method Signature

```typescript
inviteMyselfToInstance(options: {
  worldId: string;
  instanceId: string;
}): Promise<SentNotification>
```

#### Parameters

- **`options`** (object):

  - **`worldId`** (string, required):  
    The world ID of the instance you want to join.

  - **`instanceId`** (string, required):  
    The instance ID of the instance you want to join.

#### Returns

- **`Promise<SentNotification>`**: A promise that resolves to the sent notification object.

#### Example Usage

```typescript
// Example: Invite yourself to an instance
const selfInviteNotification = await vrchatApi.invitesApi.inviteMyselfToInstance({
  worldId: 'wrld_abcdef12-3456-7890-abcd-ef1234567890',
  instanceId: 'wrld_abcdef12-3456-7890-abcd-ef1234567890:12345~hidden(usr_abcdef12-3456-7890-abcd-ef1234567890)',
});
console.log(selfInviteNotification);
```

</details>

---

### 3. `requestInvite`

<details>
<summary>Request an invite from a user.</summary>

#### Purpose

Send a request to another user asking them to invite you to their current instance. This creates a notification of type `requestInvite` for the recipient.

#### Method Signature

```typescript
requestInvite(options: {
  userId: string;
  messageSlot: number;
}): Promise<Notification>
```

#### Parameters

- **`options`** (object):

  - **`userId`** (string, required):  
    The user ID of the user from whom you are requesting an invite.

  - **`messageSlot`** (number, required):  
    The slot number of the request message to use. Valid values are between 1 and 11.

#### Returns

- **`Promise<Notification>`**: A promise that resolves to the notification object representing the request.

#### Example Usage

```typescript
// Example: Request an invite from a user
const requestNotification = await vrchatApi.invitesApi.requestInvite({
  userId: 'usr_abcdef12-3456-7890-abcd-ef1234567890',
  messageSlot: 1,
});
console.log(requestNotification);
```

</details>

---

### 4. `respondInvite`

<details>
<summary>Respond to an invite request.</summary>

#### Purpose

Respond to an invite request by sending an invite to the user who requested it. The `notificationId` is the ID of the `requestInvite` notification you received.

#### Method Signature

```typescript
respondInvite(options: {
  notificationId: string;
  responseSlot: number;
}): Promise<Notification>
```

#### Parameters

- **`options`** (object):

  - **`notificationId`** (string, required):  
    The ID of the invite request notification to respond to.

  - **`responseSlot`** (number, required):  
    The slot number of the response message to use. Valid values are between 1 and 11.

#### Returns

- **`Promise<Notification>`**: A promise that resolves to the notification object representing the sent invite.

#### Example Usage

```typescript
// Example: Respond to an invite request
const responseNotification = await vrchatApi.invitesApi.respondInvite({
  notificationId: 'notif_abcdef12-3456-7890-abcd-ef1234567890',
  responseSlot: 2,
});
console.log(responseNotification);
```

</details>

---

### 5. `listInviteMessages`

<details>
<summary>List your invite messages.</summary>

#### Purpose

Retrieve a list of your invite messages for a specific message type. Invite messages are templates that you can use when sending invites, requests, and responses.

#### Method Signature

```typescript
listInviteMessages(options: {
  userId: string;
  messageType: 'message' | 'response' | 'request' | 'requestResponse';
}): Promise<InviteMessage[]>
```

#### Parameters

- **`options`** (object):

  - **`userId`** (string, required):  
    Your user ID. Admin credentials are required to view messages of other users.

  - **`messageType`** (string, required):  
    The type of messages to retrieve. Valid values are:
    - `'message'`: Messages used during normal invites.
    - `'response'`: Messages used when replying to a message.
    - `'request'`: Messages used when requesting an invite.
    - `'requestResponse'`: Messages used when replying to an invite request.

#### Returns

- **`Promise<InviteMessage[]>`**: A promise that resolves to an array of invite messages.

#### Example Usage

```typescript
// Example: List your invite messages of type 'message'
const inviteMessages = await vrchatApi.invitesApi.listInviteMessages({
  userId: 'usr_yourUserIdHere',
  messageType: 'message',
});
console.log(inviteMessages);
```

</details>

---

### 6. `getInviteMessage`

<details>
<summary>Get a specific invite message.</summary>

#### Purpose

Retrieve a specific invite message by slot number and message type.

#### Method Signature

```typescript
getInviteMessage(options: {
  userId: string;
  messageType: 'message' | 'response' | 'request' | 'requestResponse';
  slot: number;
}): Promise<InviteMessage>
```

#### Parameters

- **`options`** (object):

  - **`userId`** (string, required):  
    Your user ID. Admin credentials are required to view messages of other users.

  - **`messageType`** (string, required):  
    The type of message. See `listInviteMessages` for valid values.

  - **`slot`** (number, required):  
    The slot number of the message. Valid values are between 0 and 11.

#### Returns

- **`Promise<InviteMessage>`**: A promise that resolves to the invite message object.

#### Example Usage

```typescript
// Example: Get a specific invite message
const inviteMessage = await vrchatApi.invitesApi.getInviteMessage({
  userId: 'usr_yourUserIdHere',
  messageType: 'message',
  slot: 1,
});
console.log(inviteMessage);
```

</details>

---

### 7. `updateInviteMessage`

<details>
<summary>Update an invite message.</summary>

#### Purpose

Update a specific invite message with new content. Updating a message sets a cooldown timer of 60 minutes during which you cannot edit the same message again.

#### Method Signature

```typescript
updateInviteMessage(options: {
  userId: string;
  messageType: 'message' | 'response' | 'request' | 'requestResponse';
  slot: number;
  message: string;
}): Promise<InviteMessage[]>
```

#### Parameters

- **`options`** (object):

  - **`userId`** (string, required):  
    Your user ID. Admin credentials are required to update messages of other users.

  - **`messageType`** (string, required):  
    The type of message. See `listInviteMessages` for valid values.

  - **`slot`** (number, required):  
    The slot number of the message. Valid values are between 0 and 11.

  - **`message`** (string, required):  
    The new message content.

#### Returns

- **`Promise<InviteMessage[]>`**: A promise that resolves to an array of invite messages after the update.

#### Example Usage

```typescript
// Example: Update an invite message
const updatedMessages = await vrchatApi.invitesApi.updateInviteMessage({
  userId: 'usr_yourUserIdHere',
  messageType: 'message',
  slot: 1,
  message: 'Join me for an adventure!',
});
console.log(updatedMessages);
```

</details>

---

### 8. `resetInviteMessage`

<details>
<summary>Reset an invite message to default.</summary>

#### Purpose

Reset a specific invite message back to its original default message. Resetting respects the rate limit; you cannot reset a message within the 60-minute cooldown after updating it.

#### Method Signature

```typescript
resetInviteMessage(options: {
  userId: string;
  messageType: 'message' | 'response' | 'request' | 'requestResponse';
  slot: number;
}): Promise<InviteMessage[]>
```

#### Parameters

- **`options`** (object):

  - **`userId`** (string, required):  
    Your user ID. Admin credentials are required to reset messages of other users.

  - **`messageType`** (string, required):  
    The type of message. See `listInviteMessages` for valid values.

  - **`slot`** (number, required):  
    The slot number of the message. Valid values are between 0 and 11.

#### Returns

- **`Promise<InviteMessage[]>`**: A promise that resolves to an array of invite messages after the reset.

#### Example Usage

```typescript
// Example: Reset an invite message to default
const messagesAfterReset = await vrchatApi.invitesApi.resetInviteMessage({
  userId: 'usr_yourUserIdHere',
  messageType: 'message',
  slot: 1,
});
console.log(messagesAfterReset);
```

</details>

---

## Additional Types and Enums

### MessageType Enum

```typescript
enum MessageType {
  Message = 'message',
  Response = 'response',
  Request = 'request',
  RequestResponse = 'requestResponse',
}
```

### InviteMessage Type

```typescript
type InviteMessage = {
  id: string; // InviteMessageIdType
  slot: number;
  message: string;
  messageType: MessageType;
  updatedAt: string;
  remainingCooldownMinutes: number;
  canBeUpdated: boolean;
};
```

---

### **Endpoints:**

1. `inviteUser` - Send an invite to a user.
2. `inviteMyselfToInstance` - Invite yourself to an instance.
3. `requestInvite` - Request an invite from a user.
4. `respondInvite` - Respond to an invite request.
5. `listInviteMessages` - List your invite messages.
6. `getInviteMessage` - Get a specific invite message.
7. `updateInviteMessage` - Update an invite message.
8. `resetInviteMessage` - Reset an invite message to default.

---