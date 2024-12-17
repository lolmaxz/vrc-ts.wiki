# Prints API Documentation

The **Prints API** allows you to retrieve a list of "prints" associated with a specific user. A "print" can be thought of as a captured moment or snapshot within VRChat, often including associated metadata such as the world and user information.

---

## Index

1. [Overview](#1-overview)
2. [Authentication](#2-authentication)
3. [Available Endpoints](#3-available-endpoints)
   - [`listPrints`](#listprints)
4. [Data Types](#4-data-types)
   - [`Prints` Type](#prints-type)
5. [Example Usage](#5-example-usage)

---

## 1. Overview

The Prints API lets you retrieve snapshots ("prints") taken by or associated with a given user. This might include images captured in various worlds, along with metadata like the world name, author information, and timestamps.

---

## 2. Authentication

You must be authenticated to use the Prints API. Ensure that you have successfully logged in using the `VRChatAPI` class and any necessary 2FA steps before calling `listPrints`.

For authentication details, refer to the main [README authentication section](#authenticating).

---

## 3. Available Endpoints

### `listPrints`

**Purpose:** Retrieve a list of prints associated with a given user.

**Method Signature:**

```typescript
listPrints(userId: UserIdType): Promise<Prints[]>
```

**Parameters:**

- **`userId`** (`UserIdType`, required):
  The ID of the user whose prints you want to retrieve.

**Returns:**

- **`Promise<Prints[]>`**:
  An array of `Prints` objects, each representing a captured print associated with the specified user.

**Example Usage:**

```typescript
import { VRChatAPI } from 'vrc-ts';

const api = new VRChatAPI();

async function getUserPrints(userId: string) {
  try {
    await api.login();
    const prints = await api.printsApi.listPrints(userId);
    console.log(`User ${userId} has ${prints.length} prints.`);
    prints.forEach((print) => {
      console.log(`Print ID: ${print.id}, World: ${print.worldName}, Author: ${print.authorName}`);
    });
  } catch (error) {
    console.error('Failed to retrieve prints:', error);
  }
}

getUserPrints('usr_abcdef12-3456-7890-abcd-ef1234567890');
```

---

## 4. Data Types

### `Prints` Type

```typescript
type Prints = {
  authorId: string;        // The User ID of the author of the print
  authorName: string;      // The display name of the author
  createdAt: string;       // The timestamp when the print was created
  files: {
    fileId: string;        // File ID of the image
    image: string;         // URL of the image
  };
  id: string;              // The ID of the Print
  note?: string;           // Optional note attached to the print
  ownerId: string;         // The User ID of the current owner of the print
  sharedBy: string;        // The User ID of the user who shared this print
  timestamp: string;       // Another timestamp associated with the print
  worldId: string;         // The World ID where the print was taken
  worldName: string;       // The name of the world the print was taken in
};
```

**Key Fields:**

- **`authorId`** / **`authorName`**: Identifies the original creator/author of the print.
- **`ownerId`**: The current owner of the print. This might differ from the `authorId` if the print has changed ownership.
- **`files`**: Contains file-related information, including a URL to the image file.
- **`worldId`** / **`worldName`**: Identifies where the print was taken.

---

## 5. Example Usage

```typescript
import { VRChatAPI } from 'vrc-ts';

async function showUserPrints() {
  const api = new VRChatAPI();
  await api.login();

  const userId = 'usr_c1644b5b-3ca4-45b4-97c6-a2a0de70d469';
  const prints = await api.printsApi.listPrints(userId);

  console.log(`User ${userId} has ${prints.length} prints:`);
  for (const print of prints) {
    console.log(`- Print ${print.id} taken in ${print.worldName} by ${print.authorName}`);
    console.log(`  Image URL: ${print.files.image}`);
    if (print.note) {
      console.log(`  Note: ${print.note}`);
    }
  }
}

showUserPrints();
```

---

**Note:** As with other endpoints, ensure that you are logged in and authenticated before calling `listPrints`. The VRChat API might evolve over time, so consider checking the repository or VRChat community sources for the most up-to-date information.

Happy printing!