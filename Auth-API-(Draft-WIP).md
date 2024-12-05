Certainly! Here's the updated **Auth API Documentation** with collapsible sections using `<details>` and `<summary>` tags to make it easier to digest.

# Auth API Documentation

The **Auth API** allows you to manage authentication-related tasks such as retrieving the current user information, verifying two-factor authentication codes, checking user existence, and logging out.

---

## Index

1. [`getCurrentUser`](#1-getcurrentuser) - Get information about the currently authenticated user.

2. [`userExist`](#2-userexist) - Check if a user exists by username, display name, or email.

3. [`verify2FACodeTOTP`](#3-verify2facodetotp) - Verify a two-factor authentication code using TOTP.

4. [`verify2FAEmailCode`](#4-verify2faemailcode) - Verify a two-factor authentication code sent via email.

5. [`verifyAuthToken`](#5-verifyauthtoken) - Verify if the current authentication token is valid.

6. [`logout`](#6-logout) - Log out of the current session.

---

## Endpoints

### 1. `getCurrentUser`

<details>
<summary>Get information about the currently authenticated user.</summary>

#### Purpose

Get information about the currently authenticated user.

#### Method Signature

```typescript
getCurrentUser(): Promise<CurrentUser>
```

#### Parameters

- **None**

#### Returns

- **`Promise<CurrentUser>`**: A promise that resolves to a `CurrentUser` object containing detailed information about the authenticated user.

#### Example Usage

```typescript
// Example: Get information about the current user
const currentUser = await vrchatApi.authApi.getCurrentUser();
console.log(currentUser);
```

</details>

---

### 2. `userExist`

<details>
<summary>Check if a user exists by username, display name, or email.</summary>

#### Purpose

Check if a user exists by username, display name, or email.

#### Method Signature

```typescript
userExist(params: {
  email?: string;
  displayName?: string;
  userId?: string;
  excludeUserId?: string;
}): Promise<{ userExists: boolean; nameOk: boolean }>
```

#### Parameters

- **`params`** (object):

  At least one of the following fields is required:

  - **`email`** (string, optional):  
    The email address to check.

  - **`displayName`** (string, optional):  
    The display name to check.

  - **`userId`** (string, optional):  
    The user ID to check.

  Optional field:

  - **`excludeUserId`** (string, optional):  
    Exclude a specific user ID from the check (useful when changing your own display name or email to prevent self-conflict).

#### Returns

- **`Promise<{ userExists: boolean; nameOk: boolean }>`**: A promise that resolves to an object indicating whether the user exists and if the name is acceptable.

#### Example Usage

```typescript
// Example: Check if a username is available
const result = await vrchatApi.authApi.userExist({ displayName: 'NewDisplayName' });
console.log(result); // { userExists: false, nameOk: true }

// Example: Check if an email is already in use
const emailCheck = await vrchatApi.authApi.userExist({ email: 'test@example.com' });
console.log(emailCheck); // { userExists: true, nameOk: false }
```

</details>

---

### 3. `verify2FACodeTOTP`

<details>
<summary>Verify a two-factor authentication code using TOTP.</summary>

#### Purpose

Verify a two-factor authentication code using Time-based One-Time Password (TOTP).

#### Method Signature

```typescript
verify2FACodeTOTP(): Promise<{ verified: boolean }>
```

#### Parameters

- **None**

  This method uses the 2FA code from the environment variable `TOTP_2FA_CODE` or generates one using the `VRCHAT_2FA_SECRET` if provided.

#### Returns

- **`Promise<{ verified: boolean }>`**: A promise that resolves to an object indicating whether the 2FA verification was successful.

#### Example Usage

```typescript
// Example: Verify 2FA code using TOTP
const verificationResult = await vrchatApi.authApi.verify2FACodeTOTP();
console.log(verificationResult); // { verified: true }
```

**Note:** Ensure that you have set the environment variable `TOTP_2FA_CODE` or `VRCHAT_2FA_SECRET` before using this method.

</details>

---

### 4. `verify2FAEmailCode`

<details>
<summary>Verify a two-factor authentication code sent via email.</summary>

#### Purpose

Verify a two-factor authentication code sent via email.

#### Method Signature

```typescript
verify2FAEmailCode(): Promise<{ verified: boolean }>
```

#### Parameters

- **None**

  This method uses the 2FA code from the environment variable `EMAIL_2FA_CODE`.

#### Returns

- **`Promise<{ verified: boolean }>`**: A promise that resolves to an object indicating whether the 2FA verification was successful.

#### Example Usage

```typescript
// Example: Verify 2FA code received via email
const verificationResult = await vrchatApi.authApi.verify2FAEmailCode();
console.log(verificationResult); // { verified: true }
```

**Note:** Ensure that you have set the environment variable `EMAIL_2FA_CODE` with the code received via email before using this method.

</details>

---

### 5. `verifyAuthToken`

<details>
<summary>Verify if the current authentication token is valid.</summary>

#### Purpose

Verify if the current authentication token is valid.

#### Method Signature

```typescript
verifyAuthToken(): Promise<{ ok: boolean; token: string }>
```

#### Parameters

- **None**

#### Returns

- **`Promise<{ ok: boolean; token: string }>`**: A promise that resolves to an object indicating whether the token is valid and returns the token.

#### Example Usage

```typescript
// Example: Verify the authentication token
const authStatus = await vrchatApi.authApi.verifyAuthToken();
console.log(authStatus); // { ok: true, token: 'auth_token_string' }
```

</details>

---

### 6. `logout`

<details>
<summary>Log out of the current session.</summary>

#### Purpose

Log out of the current session.

#### Method Signature

```typescript
logout(): Promise<{ success: { message: string; status_code: number } }>
```

#### Parameters

- **None**

#### Returns

- **`Promise<{ success: { message: string; status_code: number } }>`**: A promise that resolves to a success message upon logging out.

#### Example Usage

```typescript
// Example: Log out of the current session
const logoutResult = await vrchatApi.authApi.logout();
console.log(logoutResult); // { success: { message: 'Success', status_code: 200 } }
```

</details>

---

**Note:** Some methods require environment variables to be set for them to function correctly. Ensure you have configured your environment variables as needed.

---