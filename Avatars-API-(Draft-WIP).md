# Avatar API Documentation

The **Avatar API** allows you to manage avatars in VRChat—create, update, delete, and search for avatars.

---

## Index

1. [`getOwnAvatar`](#1-getownavatar) - Get the current avatar for the logged-in user.

2. [`searchAvatars`](#2-searchavatars) - Search and list avatars by query filters.

3. [`createAvatar`](#3-createavatar) - Create a new avatar.

4. [`getAvatar`](#4-getavatar) - Get information about a specific avatar.

5. [`updateAvatar`](#5-updateavatar) - Update information about a specific avatar.

6. [`deleteAvatar`](#6-deleteavatar) - Delete an avatar.

7. [`selectAvatar`](#7-selectavatar) - Switch to a specific avatar.

8. [`selectFallbackAvatar`](#8-selectfallbackavatar) - Set a specific avatar as your fallback avatar.

9. [`listFavoritedAvatars`](#9-listfavoritedavatars) - List favorited avatars.

10. [`getImpostorQueueStats`](#10-getImpostorQueueStats) - Lets you know the average time for treating an impostor.

11. [`generateImpostor`](#11-generateImpostor) - Generate an Impostor

12. [`deleteImpostor`](#12-deleteImpostor) - Delete an Impostor

---

## Endpoints

### 1. `getOwnAvatar`

<details>
<summary>Get the current avatar for the logged-in user.</summary>

#### Purpose

Get the current avatar for the logged-in user. This will return an error if used for any other user than the one logged in.

#### Method Signature

```typescript
getOwnAvatar(options: { userId: string }): Promise<Avatar>
```

#### Parameters

- **`options`** (object):
  - **`userId`** (string, required):  
    The ID of the user to get the avatar from. Should be the logged-in user's ID.

#### Returns

- **`Promise<Avatar>`**: A promise that resolves to an `Avatar` object.

#### Example Usage

```typescript
// Example: Get your own current avatar
const userId = 'usr_12345678-1234-1234-1234-1234567890ab';
const avatar = await vrchatApi.avatarsApi.getOwnAvatar({ userId });
console.log(avatar);
```

</details>

---

### 2. `searchAvatars`

<details>
<summary>Search and list avatars by query filters.</summary>

#### Purpose

Search and list avatars by query filters. You can only search your own or featured avatars. It is not possible as a normal user to search other people's avatars.

#### Method Signature

```typescript
searchAvatars(options: {
  featured?: boolean;
  sort?: string;
  user?: string;
  userId?: string;
  n?: number;
  order?: 'ascending' | 'descending';
  offset?: number;
  tags?: string;
  noTags?: string;
  releaseStatus?: 'public' | 'private' | 'hidden' | 'all';
  maxUnityVersion?: string;
  minUnityVersion?: string;
  platform?: string;
}): Promise<Avatar[]>
```

#### Parameters

- **`options`** (object):
  - **`featured`** (boolean, optional):  
    Whether to search for featured avatars. Defaults to `false`.
  - **`sort`** (string, optional):  
    Sorting option. Default is `'popularity'`.
  - **`user`** (string, optional):  
    The username to search avatars for. Only works for yourself. Default is `'me'`.
  - **`userId`** (string, optional):  
    The user ID of the user who uploaded the avatar.
  - **`n`** (number, optional):  
    Number of results to return (1-100). Default is `60`.
  - **`order`** (`'ascending'` | `'descending'`, optional):  
    Order of the results. Default is `'descending'`.
  - **`offset`** (number, optional):  
    Offset of the results. Must be 0 or greater. Default is `0`.
  - **`tags`** (string, optional):  
    Tags to include (comma-separated). Any of the tags need to be present.
  - **`noTags`** (string, optional):  
    Tags to exclude (comma-separated). None of the tags may be present.
  - **`releaseStatus`** (`'public'` | `'private'` | `'hidden'` | `'all'`, optional):  
    Release status of the avatars. Default is `'all'`.
  - **`maxUnityVersion`** (string, optional):  
    Maximum Unity version supported by the asset.
  - **`minUnityVersion`** (string, optional):  
    Minimum Unity version supported by the asset.
  - **`platform`** (string, optional):  
    Platform of the avatar.

#### Returns

- **`Promise<Avatar[]>`**: A promise that resolves to an array of `Avatar` objects.

#### Example Usage

```typescript
// Example: Search for your own private avatars
const avatars = await vrchatApi.avatarsApi.searchAvatars({
  user: 'me',
  releaseStatus: 'private',
  n: 10,
});
console.log(avatars);

// Example: Search for featured avatars
const featuredAvatars = await vrchatApi.avatarsApi.searchAvatars({
  featured: true,
  sort: 'popularity',
  n: 20,
});
console.log(featuredAvatars);
```

</details>

---

### 3. `createAvatar`

<details>
<summary>Create a new avatar.</summary>

#### Purpose

Create a new avatar. It's possible to optionally specify an ID if you want a custom one. Attempting to create an avatar with an already claimed ID will result in a database error.

#### Method Signature

```typescript
createAvatar(options: {
  assetUrl?: string;
  id?: string;
  name: string;
  description?: string;
  tags?: string[];
  imageUrl: string;
  releaseStatus?: 'public' | 'private' | 'hidden' | 'all';
  version?: number;
  unityPackageUrl?: string;
  unityVersion?: string;
}): Promise<Avatar>
```

#### Parameters

- **`options`** (object):
  - **`name`** (string, required):  
    Name of the avatar.
  - **`imageUrl`** (string, required):  
    The image URL of the avatar.
  - **`assetUrl`** (string, optional):  
    Asset URL of the avatar.
  - **`id`** (string, optional):  
    Custom avatar ID (must follow avatar ID pattern).
  - **`description`** (string, optional):  
    Description of the avatar.
  - **`tags`** (string[], optional):  
    Tags associated with the avatar.
  - **`releaseStatus`** (`'public'` | `'private'` | `'hidden'` | `'all'`, optional):  
    Release status of the avatar. Default is `'public'`.
  - **`version`** (number, optional):  
    Version number of the avatar.
  - **`unityPackageUrl`** (string, optional):  
    Unity package URL of the avatar.
  - **`unityVersion`** (string, optional):  
    Unity version used for the avatar.

#### Returns

- **`Promise<Avatar>`**: A promise that resolves to the created `Avatar` object.

#### Example Usage

```typescript
// Example: Create a new avatar
const newAvatar = await vrchatApi.avatarsApi.createAvatar({
  name: 'My New Avatar',
  imageUrl: 'https://example.com/avatar-image.png',
  description: 'This is my new avatar.',
  tags: ['cool', 'custom'],
  releaseStatus: 'private',
});
console.log(newAvatar);
```

</details>

---

### 4. `getAvatar`

<details>
<summary>Get information about a specific avatar.</summary>

#### Purpose

Retrieve information about a specific avatar by its ID.

#### Method Signature

```typescript
getAvatar(options: { avatarId: string }): Promise<Avatar>
```

#### Parameters

- **`options`** (object):
  - **`avatarId`** (string, required):  
    The ID of the avatar to retrieve.

#### Returns

- **`Promise<Avatar>`**: A promise that resolves to the `Avatar` object.

#### Example Usage

```typescript
// Example: Get information about a specific avatar
const avatarId = 'avtr_12345678-1234-1234-1234-1234567890ab';
const avatarInfo = await vrchatApi.avatarsApi.getAvatar({ avatarId });
console.log(avatarInfo);
```

</details>

---

### 5. `updateAvatar`

<details>
<summary>Update information about a specific avatar.</summary>

#### Purpose

Update information about a specific avatar. You can update fields like name, description, tags, image URL, release status, etc.

#### Method Signature

```typescript
updateAvatar(options: {
  avatarId: string;
  assetUrl?: string;
  id?: string;
  name?: string;
  description?: string;
  tags?: string[];
  imageUrl?: string;
  releaseStatus?: 'public' | 'private' | 'hidden' | 'all';
  version?: number;
  unityPackageUrl?: string;
  unityVersion?: string;
}): Promise<Avatar>
```

#### Parameters

- **`options`** (object):
  - **`avatarId`** (string, required):  
    The ID of the avatar to update.
  - **Other optional fields**:  
    Any of the fields you want to update (same as in `createAvatar`).

#### Returns

- **`Promise<Avatar>`**: A promise that resolves to the updated `Avatar` object.

#### Example Usage

```typescript
// Example: Update the name and description of an avatar
const updatedAvatar = await vrchatApi.avatarsApi.updateAvatar({
  avatarId: 'avtr_12345678-1234-1234-1234-1234567890ab',
  name: 'Updated Avatar Name',
  description: 'Updated description.',
});
console.log(updatedAvatar);
```

</details>

---

### 6. `deleteAvatar`

<details>
<summary>Delete an avatar.</summary>

#### Purpose

Delete an avatar. Note that an avatar is never fully "deleted"; only its `releaseStatus` is set to `'hidden'` and the linked files are deleted. The `avatarId` is permanently reserved.

#### Method Signature

```typescript
deleteAvatar(options: { avatarId: string }): Promise<Avatar>
```

#### Parameters

- **`options`** (object):
  - **`avatarId`** (string, required):  
    The ID of the avatar to delete.

#### Returns

- **`Promise<Avatar>`**: A promise that resolves to the `Avatar` object with updated status.

#### Example Usage

```typescript
// Example: Delete an avatar
const deletedAvatar = await vrchatApi.avatarsApi.deleteAvatar({
  avatarId: 'avtr_12345678-1234-1234-1234-1234567890ab',
});
console.log(deletedAvatar);
```

</details>

---

### 7. `selectAvatar`

<details>
<summary>Switch to a specific avatar.</summary>

#### Purpose

Switches your current avatar to the specified avatar.

#### Method Signature

```typescript
selectAvatar(options: { avatarId: string }): Promise<CurrentUser>
```

#### Parameters

- **`options`** (object):
  - **`avatarId`** (string, required):  
    The ID of the avatar to switch to.

#### Returns

- **`Promise<CurrentUser>`**: A promise that resolves to the updated `CurrentUser` object.

#### Example Usage

```typescript
// Example: Switch to a specific avatar
const updatedUser = await vrchatApi.avatarsApi.selectAvatar({
  avatarId: 'avtr_12345678-1234-1234-1234-1234567890ab',
});
console.log(updatedUser);
```

</details>

---

### 8. `selectFallbackAvatar`

<details>
<summary>Set a specific avatar as your fallback avatar.</summary>

#### Purpose

Sets a specific avatar as your fallback avatar.

#### Method Signature

```typescript
selectFallbackAvatar(options: { avatarId: string }): Promise<CurrentUser>
```

#### Parameters

- **`options`** (object):
  - **`avatarId`** (string, required):  
    The ID of the avatar to set as your fallback avatar.

#### Returns

- **`Promise<CurrentUser>`**: A promise that resolves to the updated `CurrentUser` object.

#### Example Usage

```typescript
// Example: Set a specific avatar as your fallback avatar
const updatedUser = await vrchatApi.avatarsApi.selectFallbackAvatar({
  avatarId: 'avtr_12345678-1234-1234-1234-1234567890ab',
});
console.log(updatedUser);
```

</details>

---

### 9. `listFavoritedAvatars`

<details>
<summary>List favorited avatars.</summary>

#### Purpose

Search and list favorited avatars by query filters.

#### Method Signature

```typescript
listFavoritedAvatars(options?: {
  featured?: boolean;
  sort?: string;
  n?: number;
  order?: 'ascending' | 'descending';
  offset?: number;
  tags?: string;
  noTags?: string;
  releaseStatus?: 'public' | 'private' | 'hidden' | 'all';
  maxUnityVersion?: string;
  minUnityVersion?: string;
  platform?: string;
  userId?: string;
}): Promise<Avatar[]>
```

#### Parameters

- **`options`** (object, optional):
  - **`featured`** (boolean, optional):  
    Whether to include featured avatars. Default is `false`.
  - **`sort`** (string, optional):  
    Sorting option. Default is `'popularity'`.
  - **`n`** (number, optional):  
    Number of results to return (1-100). Default is `60`.
  - **`order`** (`'ascending'` | `'descending'`, optional):  
    Order of the results. Default is `'descending'`.
  - **`offset`** (number, optional):  
    Offset of the results. Must be 0 or greater. Default is `0`.
  - **`tags`** (string, optional):  
    Tags to include (comma-separated). Any of the tags need to be present.
  - **`noTags`** (string, optional):  
    Tags to exclude (comma-separated). None of the tags may be present.
  - **`releaseStatus`** (`'public'` | `'private'` | `'hidden'` | `'all'`, optional):  
    Release status of the avatars. Default is `'all'`.
  - **`maxUnityVersion`** (string, optional):  
    Maximum Unity version supported by the asset.
  - **`minUnityVersion`** (string, optional):  
    Minimum Unity version supported by the asset.
  - **`platform`** (string, optional):  
    Platform of the avatars.
  - **`userId`** (string, optional):  
    User ID to filter avatars by.

#### Returns

- **`Promise<Avatar[]>`**: A promise that resolves to an array of favorited `Avatar` objects.

#### Example Usage

```typescript
// Example: List your favorited avatars
const favoritedAvatars = await vrchatApi.avatarsApi.listFavoritedAvatars();
console.log(favoritedAvatars);

// Example: List favorited avatars with specific tags
const avatarsWithTags = await vrchatApi.avatarsApi.listFavoritedAvatars({
  tags: 'cute,kawaii',
  n: 10,
});
console.log(avatarsWithTags);
```

</details>

---

### 10. `getImpostorQueueStats`

<details>
<summary>Get the current average time for generating an Impostor</summary>

#### Method Signature

```typescript
getImpostorQueueStats(): Promise<ImpostorQueue>
```

#### Returns

- **`Promise<ImpostorQueue>`**: A promise that resolves to an `ImpostorQueue` object.

#### Example Usage

```typescript
// Example: Get current Queue status
const queueStats = await vrchatApi.avatarsApi.getImpostorQueueStats();
console.log(queueStats);
```

</details>

---

### 11. `generateImpostor`

<details>
<summary>Generate an Impostor</summary>

#### Purpose

Generate an Impostor for an avatar. This will create a new Impostor for the specified avatar.

#### Method Signature

```typescript
generateImpostor(options: { avatarId: string }): Promise<ImpostorCreation>
```

#### Parameters

- **`options`** (object):
  - **`AvatarId`** (string, required):  
    The ID of the avatar to generate an Impostor for.

#### Returns

- **`Promise<ImpostorCreation>`**: A promise that resolves to an `ImpostorCreation` object.

#### Example Usage

```typescript
// Example: Generate an impostor, get impostor generation data.
const avatarId: 'avtr_12345678-1234-1234-1234-1234567890ab',
const impostorGenerateData = await vrchatApi.avatarsApi.generateImpostor({ avatarId });
console.log(impostorGenerateData);
```

</details>

---

### 12. `deleteImpostor`

<details>
<summary>Delete an Impostor</summary>

#### Purpose

Delete an Impostor for an avatar. This will delete the specified Impostor from the avatar ID.

#### Method Signature

```typescript
deleteImpostor(options: { avatarId: string }): Promise<ImpostorDeletion>
```

#### Parameters

- **`options`** (object):
  - **`AvatarId`** (string, required):
    The ID of the avatar to delete the Impostor from.

#### Returns

- **`Promise<ImpostorDeletion>`**: A promise that resolves to an `ImpostorDeletion` object.

#### Example Usage

```typescript
// Example: Get data about deleted Impostor
const avatarId: 'avtr_12345678-1234-1234-1234-1234567890ab',
const deleteImpostor = await vrchatApi.avatarsApi.deleteImpostor({ avatarId });
console.log(deleteImpostor);
```

</details>

---

**Note:** Some methods may require the user to be authenticated. Ensure you have successfully logged in before using these methods.

Please replace placeholder IDs like `'avtr_12345678-1234-1234-1234-1234567890ab'` with actual IDs as needed.

---