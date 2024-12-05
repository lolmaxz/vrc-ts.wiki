# Economy API Documentation

The **Economy API** allows you to interact with VRChat's economy features, such as managing transactions, subscriptions, product listings, purchases, and more. This API enables you to retrieve information about your own transactions, subscriptions, and balance, as well as interact with the Tilia integration for processing payments.

---

## Index

1. [`listSteamTransactions`](#1-liststeamtransactions) - List your Steam transactions.
2. [`getSteamTransaction`](#2-getsteamtransaction) - Get details of a specific Steam transaction. **Deprecated**
3. [`getCurrentSubscriptions`](#3-getcurrentsubscriptions) - Retrieve your current subscriptions.
4. [`listSubscriptions`](#4-listsubscriptions) - List available subscription plans.
5. [`getLicenseGroup`](#5-getlicensegroup) - Get information about a license group.
6. [`getProductListing`](#6-getproductlisting) - Retrieve a specific product listing.
7. [`getUserProductListings`](#7-getuserproductlistings) - Get product listings of a user.
8. [`listTokenBundles`](#8-listtokenbundles) - List available token bundles.
9. [`getTiliaStatus`](#9-gettiliastatus) - Get Tilia integration status.
10. [`getTiliaTOS`](#10-gettiliatos) - Get Tilia Terms of Service status for a user.
11. [`getOwnPurchases`](#11-getownpurchases) - Retrieve your purchases.
12. [`getOwnTransactions`](#12-getowntransactions) - Retrieve your transactions.
13. [`getTiliaSyncData`](#13-gettiliasyncdata) - Get Tilia sync data for a user.
14. [`getBalance`](#14-getbalance) - Get your account balance.
15. [`getLicenses`](#15-getlicenses) - Get license information.

---

## Endpoints

### 1. `listSteamTransactions`

<details>
<summary>List your Steam transactions.</summary>

#### Purpose

Retrieve a list of your Steam transactions associated with your VRChat account.

#### Method Signature

```typescript
listSteamTransactions(): Promise<SteamTransaction[]>
```

#### Parameters

- **No parameters**

#### Returns

- **`Promise<SteamTransaction[]>`**: A promise that resolves to an array of Steam transaction objects.

#### Example Usage

```typescript
// Example: List your Steam transactions
const steamTransactions = await vrchatApi.economyApi.listSteamTransactions();
console.log(steamTransactions);
```

</details>

---

### 2. `getSteamTransaction`

<details>
<summary>Get details of a specific Steam transaction. **Deprecated**</summary>

#### Purpose

Retrieve detailed information about a specific Steam transaction by its transaction ID.

#### Method Signature

```typescript
getSteamTransaction(options: {
  transactionId: string;
}): Promise<SteamTransaction>
```

#### Parameters

- **`options`** (object):

  - **`transactionId`** (string, required):  
    The ID of the Steam transaction to retrieve.

#### Returns

- **`Promise<SteamTransaction>`**: A promise that resolves to the Steam transaction object.

#### **Deprecated**

⚠️ This endpoint is deprecated and may be removed in future updates.

#### Example Usage

```typescript
// Example: Get a specific Steam transaction (Deprecated)
const steamTransaction = await vrchatApi.economyApi.getSteamTransaction({
  transactionId: 'txn_abcdef12-3456-7890-abcd-ef1234567890',
});
console.log(steamTransaction);
```

</details>

---

### 3. `getCurrentSubscriptions`

<details>
<summary>Retrieve your current subscriptions.</summary>

#### Purpose

Get a list of your active subscriptions, such as VRChat Plus subscriptions.

#### Method Signature

```typescript
getCurrentSubscriptions(): Promise<SubscriptionComplete[]>
```

#### Parameters

- **No parameters**

#### Returns

- **`Promise<SubscriptionComplete[]>`**: A promise that resolves to an array of subscription objects.

#### Example Usage

```typescript
// Example: Get your current subscriptions
const currentSubscriptions = await vrchatApi.economyApi.getCurrentSubscriptions();
console.log(currentSubscriptions);
```

</details>

---

### 4. `listSubscriptions`

<details>
<summary>List available subscription plans.</summary>

#### Purpose

Retrieve a list of available subscription plans offered by VRChat.

#### Method Signature

```typescript
listSubscriptions(): Promise<Subscription[]>
```

#### Parameters

- **No parameters**

#### Returns

- **`Promise<Subscription[]>`**: A promise that resolves to an array of subscription plan objects.

#### Example Usage

```typescript
// Example: List available subscription plans
const subscriptions = await vrchatApi.economyApi.listSubscriptions();
console.log(subscriptions);
```

</details>

---

### 5. `getLicenseGroup`

<details>
<summary>Get information about a license group.</summary>

#### Purpose

Retrieve detailed information about a specific license group by its ID.

#### Method Signature

```typescript
getLicenseGroup(options: {
  licenseGroupId: string;
}): Promise<LicenseGroup>
```

#### Parameters

- **`options`** (object):

  - **`licenseGroupId`** (string, required):  
    The ID of the license group to retrieve.

#### Returns

- **`Promise<LicenseGroup>`**: A promise that resolves to the license group object.

#### Example Usage

```typescript
// Example: Get information about a license group
const licenseGroup = await vrchatApi.economyApi.getLicenseGroup({
  licenseGroupId: 'licg_abcdef12-3456-7890-abcd-ef1234567890',
});
console.log(licenseGroup);
```

</details>

---

### 6. `getProductListing`

<details>
<summary>Retrieve a specific product listing.</summary>

#### Purpose

Retrieve detailed information about a specific product listing by its ID. Optionally, you can hydrate the listing to include more detailed information.

#### Method Signature

```typescript
getProductListing(options: {
  listingId: string;
  hydrate?: boolean; // Optional, default is false
}): Promise<Listing>
```

#### Parameters

- **`options`** (object):

  - **`listingId`** (string, required):  
    The ID of the product listing to retrieve.

  - **`hydrate`** (boolean, optional):  
    Whether to include detailed product information. Default is `false`.

#### Returns

- **`Promise<Listing>`**: A promise that resolves to the product listing object.

#### Example Usage

```typescript
// Example: Get a product listing without hydration
const listing = await vrchatApi.economyApi.getProductListing({
  listingId: 'pl_abcdef12-3456-7890-abcd-ef1234567890',
});
console.log(listing);

// Example: Get a product listing with hydration
const hydratedListing = await vrchatApi.economyApi.getProductListing({
  listingId: 'pl_abcdef12-3456-7890-abcd-ef1234567890',
  hydrate: true,
});
console.log(hydratedListing);
```

</details>

---

### 7. `getUserProductListings`

<details>
<summary>Get product listings of a user.</summary>

#### Purpose

Retrieve a list of product listings created by a specific user. Only works for your own account; you can omit the `userId` parameter if you are authenticated.

#### Method Signature

```typescript
getUserProductListings(options: {
  userId: string;
  n?: number;
  offset?: number;
  hydrate?: boolean;
  groupId?: string;
  active?: boolean;
}): Promise<Listing[]>
```

#### Parameters

- **`options`** (object):

  - **`userId`** (string, required):  
    The user ID of the user whose product listings you want to retrieve.

  - **`n`** (number, optional):  
    Number of listings to retrieve. Default is `60`.

  - **`offset`** (number, optional):  
    Offset from the first listing.

  - **`hydrate`** (boolean, optional):  
    Whether to include detailed product information.

  - **`groupId`** (string, optional):  
    Filter listings by group ID.

  - **`active`** (boolean, optional):  
    Filter listings by active status.

#### Returns

- **`Promise<Listing[]>`**: A promise that resolves to an array of product listings.

#### Example Usage

```typescript
// Example: Get your own product listings
const myListings = await vrchatApi.economyApi.getUserProductListings({
  userId: 'usr_yourUserIdHere',
  n: 20,
});
console.log(myListings);
```

</details>

---

### 8. `listTokenBundles`

<details>
<summary>List available token bundles.</summary>

#### Purpose

Retrieve a list of available token bundles that you can purchase.

#### Method Signature

```typescript
listTokenBundles(): Promise<TokenBundle[]>
```

#### Parameters

- **No parameters**

#### Returns

- **`Promise<TokenBundle[]>`**: A promise that resolves to an array of token bundle objects.

#### Example Usage

```typescript
// Example: List available token bundles
const tokenBundles = await vrchatApi.economyApi.listTokenBundles();
console.log(tokenBundles);
```

</details>

---

### 9. `getTiliaStatus`

<details>
<summary>Get Tilia integration status.</summary>

#### Purpose

Retrieve the status of Tilia integration with your VRChat account.

#### Method Signature

```typescript
getTiliaStatus(): Promise<TiliaStatus>
```

#### Parameters

- **No parameters**

#### Returns

- **`Promise<TiliaStatus>`**: A promise that resolves to an object containing Tilia integration status.

#### Example Usage

```typescript
// Example: Get Tilia integration status
const tiliaStatus = await vrchatApi.economyApi.getTiliaStatus();
console.log(tiliaStatus);
```

</details>

---

### 10. `getTiliaTOS`

<details>
<summary>Get Tilia Terms of Service status for a user.</summary>

#### Purpose

Retrieve whether a user has accepted the Tilia Terms of Service.

#### Method Signature

```typescript
getTiliaTOS(options: {
  userId?: string; // Optional, defaults to the authenticated user
}): Promise<TOS>
```

#### Parameters

- **`options`** (object):

  - **`userId`** (string, optional):  
    The user ID of the user whose Tilia TOS status you want to retrieve. If omitted, defaults to the authenticated user.

#### Returns

- **`Promise<TOS>`**: A promise that resolves to an object indicating whether the TOS has been signed.

#### Example Usage

```typescript
// Example: Get your own Tilia TOS status
const tiliaTOS = await vrchatApi.economyApi.getTiliaTOS({});
console.log(tiliaTOS);

// Example: Get Tilia TOS status for a specific user
const userTiliaTOS = await vrchatApi.economyApi.getTiliaTOS({
  userId: 'usr_abcdef12-3456-7890-abcd-ef1234567890',
});
console.log(userTiliaTOS);
```

</details>

---

### 11. `getOwnPurchases`

<details>
<summary>Retrieve your purchases.</summary>

#### Purpose

Retrieve a list of your purchases, such as products or subscriptions you've bought.

#### Method Signature

```typescript
getOwnPurchases(options: {
  buyerId?: string;
  mostRecent?: boolean;
  getAll?: boolean;
  n?: number;
  offset?: number;
}): Promise<Purchase[]>
```

#### Parameters

- **`options`** (object):

  - **`buyerId`** (string, optional):  
    Your user ID. Can be omitted if authenticated.

  - **`mostRecent`** (boolean, optional):  
    If `true`, retrieves the most recent purchases.

  - **`getAll`** (boolean, optional):  
    If `true`, retrieves all purchases.

  - **`n`** (number, optional):  
    Number of purchases to retrieve.

  - **`offset`** (number, optional):  
    Offset from the first purchase.

#### Returns

- **`Promise<Purchase[]>`**: A promise that resolves to an array of purchase objects.

#### Example Usage

```typescript
// Example: Get your own purchases
const purchases = await vrchatApi.economyApi.getOwnPurchases({
  n: 10,
});
console.log(purchases);
```

</details>

---

### 12. `getOwnTransactions`

<details>
<summary>Retrieve your transactions.</summary>

#### Purpose

Retrieve a list of your transactions, such as token purchases or product purchases.

#### Method Signature

```typescript
getOwnTransactions(options: {
  type?: 'all' | 'user_listing_purchase' | 'user_token_purchase';
  order?: 'ascending' | 'descending';
  sort?: 'created' | 'updated';
  metadata?: boolean;
  search?: string;
  n?: number;
  offset?: number;
}): Promise<Transactions>
```

#### Parameters

- **`options`** (object):

  - **`type`** (string, optional):  
    Type of transactions to retrieve. Options: `'all'`, `'user_listing_purchase'`, `'user_token_purchase'`. Default is `'all'`.

  - **`order`** (string, optional):  
    Order of results. Options: `'ascending'`, `'descending'`.

  - **`sort`** (string, optional):  
    Field to sort by. Options: `'created'`, `'updated'`.

  - **`metadata`** (boolean, optional):  
    Whether to include metadata.

  - **`search`** (string, optional):  
    Search query to filter transactions.

  - **`n`** (number, optional):  
    Number of transactions to retrieve.

  - **`offset`** (number, optional):  
    Offset from the first transaction.

#### Returns

- **`Promise<Transactions>`**: A promise that resolves to an object containing an array of transactions and the total count.

#### Example Usage

```typescript
// Example: Get all your transactions
const transactions = await vrchatApi.economyApi.getOwnTransactions({
  n: 20,
});
console.log(transactions);
```

</details>

---

### 13. `getTiliaSyncData`

<details>
<summary>Get Tilia sync data for a user.</summary>

#### Purpose

Retrieve Tilia synchronization data for a user, which includes information about their Tilia account integration.

#### Method Signature

```typescript
getTiliaSyncData(options: {
  userId?: string; // Optional, defaults to the authenticated user
}): Promise<SyncData>
```

#### Parameters

- **`options`** (object):

  - **`userId`** (string, optional):  
    The user ID of the user whose Tilia sync data you want to retrieve. If omitted, defaults to the authenticated user.

#### Returns

- **`Promise<SyncData>`**: A promise that resolves to the Tilia sync data object.

#### Example Usage

```typescript
// Example: Get your own Tilia sync data
const tiliaSyncData = await vrchatApi.economyApi.getTiliaSyncData({});
console.log(tiliaSyncData);
```

</details>

---

### 14. `getBalance`

<details>
<summary>Get your account balance.</summary>

#### Purpose

Retrieve your current VRChat account balance, typically in terms of VRChat tokens.

#### Method Signature

```typescript
getBalance(options?: {
  userId?: string; // Optional, defaults to the authenticated user
}): Promise<Balance>
```

#### Parameters

- **`options`** (object):

  - **`userId`** (string, optional):  
    Your user ID. Can be omitted if authenticated.

#### Returns

- **`Promise<Balance>`**: A promise that resolves to an object containing your account balance.

#### Example Usage

```typescript
// Example: Get your account balance
const balance = await vrchatApi.economyApi.getBalance();
console.log(balance);
```

</details>

---

### 15. `getLicenses`

<details>
<summary>Get license information.</summary>

#### Purpose

Retrieve information about a specific license by its license ID.

#### Method Signature

```typescript
getLicenses(options: {
  licenseId: string;
}): Promise<License>
```

#### Parameters

- **`options`** (object):

  - **`licenseId`** (string, required):  
    The ID of the license to retrieve.

#### Returns

- **`Promise<License>`**: A promise that resolves to the license object.

#### Example Usage

```typescript
// Example: Get information about a license
const license = await vrchatApi.economyApi.getLicenses({
  licenseId: 'lic_abcdef12-3456-7890-abcd-ef1234567890',
});
console.log(license);
```

</details>

---

## Additional Types and Enums

### SubscriptionPeriod Enum

```typescript
enum SubscriptionPeriod {
  Hour = 'hour',
  Day = 'day',
  Week = 'week',
  Month = 'month',
  Year = 'year',
}
```

### TransactionStatus Enum

```typescript
type TransactionStatus = 'active' | 'failed' | 'expired' | 'chargeback';
```

### TransactionType Enum

```typescript
enum TransactionType {
  All = 'all',
  User_Listing_Purchase = 'user_listing_purchase',
  User_Token_Purchase = 'user_token_purchase',
}
```

### LicenseType Enum

```typescript
enum LicenseType {
  Avatar = 'avatar',
  LicenseGroup = 'licenseGroup',
  Permission = 'permission',
  Product = 'product',
}
```

### DurationType Enum

```typescript
enum DurationType {
  Day = 'day',
  Month = 'month',
}
```

---

## Additional Notes

- **Authentication Required:** Most methods require you to be authenticated as the user whose data you are accessing.

- **Tilia Integration:** Tilia is the payment processing platform used by VRChat for handling real-world currency transactions.

- **Deprecated Methods:** Some endpoints, such as `getSteamTransaction`, are deprecated and may be removed in future updates.

- **Data Privacy:** Be cautious when handling sensitive data, such as Tilia account information or transaction details.

---

# Short Summary

### **Endpoints:**

  1. `listSteamTransactions`: List your Steam transactions.
  2. `getSteamTransaction`: Get details of a specific Steam transaction. **Deprecated**
  3. `getCurrentSubscriptions`: Retrieve your current subscriptions.
  4. `listSubscriptions`: List available subscription plans.
  5. `getLicenseGroup`: Get information about a license group.
  6. `getProductListing`: Retrieve a specific product listing.
  7. `getUserProductListings`: Get product listings of a user.
  8. `listTokenBundles`: List available token bundles.
  9. `getTiliaStatus`: Get Tilia integration status.
  10. `getTiliaTOS`: Get Tilia Terms of Service status for a user.
  11. `getOwnPurchases`: Retrieve your purchases.
  12. `getOwnTransactions`: Retrieve your transactions.
  13. `getTiliaSyncData`: Get Tilia sync data for a user.
  14. `getBalance`: Get your account balance.
  15. `getLicenses`: Get license information.

---

# Usage Guide

- **Managing Subscriptions:**
  - Use `getCurrentSubscriptions` to retrieve your active subscriptions.
  - Use `listSubscriptions` to view available subscription plans.

- **Handling Transactions:**
  - Use `getOwnTransactions` to retrieve your transaction history.
  - Use `getOwnPurchases` to view your purchases.

- **Product Listings:**
  - Use `getProductListing` to get details of a specific listing.
  - Use `getUserProductListings` to get listings created by a user.

- **Tilia Integration:**
  - Use `getTiliaStatus` to check if Tilia is operational.
  - Use `getTiliaTOS` to check if you have accepted the Tilia TOS.
  - Use `getTiliaSyncData` to get synchronization data with Tilia.

- **Account Balance:**
  - Use `getBalance` to check your VRChat token balance.

- **Licenses and Permissions:**
  - Use `getLicenses` to retrieve license information associated with your account.

---

**Note:** Replace placeholder IDs like `'usr_yourUserIdHere'`, `'txn_abcdef12-3456-7890-abcd-ef1234567890'`, etc., with actual IDs as needed.

Please ensure you have the necessary permissions and adhere to VRChat's terms of service when using the Economy API.

---