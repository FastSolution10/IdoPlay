# RegisterUserAppService - Mobile Developer Guide

## Overview
This document provides comprehensive documentation for the `RegisterUserAppService`, which handles user authentication and registration flows in the IDOPlay application.

## Base URL
```
https://your-api-domain.com/api/app/auth
```

---

## Table of Contents
1. [User Registration](#1-user-registration)
2. [Email Verification](#2-email-verification)
3. [Resend Verification Email](#3-resend-verification-email)
4. [User Login](#4-user-login)
5. [User Logout](#5-user-logout)
6. [Request Password Reset](#6-request-password-reset)
7. [Confirm Password Reset](#7-confirm-password-reset)
8. [Error Codes Reference](#error-codes-reference)

---

## 1. User Registration

### Endpoint
```
POST /api/app/auth/register
```

### Description
Creates a new user account with email verification. The user will receive a confirmation email and their account will be inactive until email is verified.

### Request Headers
```
Content-Type: application/json
```

### Request Body
```json
{
  "userName": "string",
  "email": "string",
  "password": "string",
  "name": "string",
  "surname": "string",
  "phoneNumber": "string",
  "userType": "Player | Coach | Organizer"
}
```

#### Field Descriptions
| Field | Type | Required | Description | Validation |
|-------|------|----------|-------------|------------|
| userName | string | Yes | Unique username | Must be unique, alphanumeric |
| email | string | Yes | User's email address | Must be valid email format and unique |
| password | string | Yes | User's password | Must meet security requirements |
| name | string | No | First name | - |
| surname | string | No | Last name | - |
| phoneNumber | string | No | Phone number | - |
| userType | enum | Yes | Type of user account | Player, Coach, or Organizer |

### Response

#### Success Response (200)
```json
{
  "success": true,
  "code": "200",
  "message": "User registered successfully",
  "data": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "email": "user@example.com",
    "userName": "johndoe",
    "isActive": false,
    "emailSent": true
  }
}
```

#### Error Responses

**Validation Error (400)**
```json
{
  "success": false,
  "code": "400",
  "message": "Validation error message",
  "data": null
}
```

**Duplicate Email (409)**
```json
{
  "success": false,
  "code": "409",
  "message": "Email already exists.",
  "data": null
}
```

**Duplicate Username (409)**
```json
{
  "success": false,
  "code": "409",
  "message": "Username already exists.",
  "data": null
}
```

**Server Error (500)**
```json
{
  "success": false,
  "code": "500",
  "message": "Unexpected server error",
  "data": null
}
```

### Flow Diagram
```
Mobile App → POST /register
              ↓
         Validate Input
              ↓
    Check Email/Username Exists
              ↓
         Create User Account
              ↓
      Create User Profile
              ↓
   Generate Email Verification Token
              ↓
    Send Confirmation Email
              ↓
   Return Registration Response
```

### Example Request (cURL)
```bash
curl -X POST "https://your-api-domain.com/api/app/auth/register" \
  -H "Content-Type: application/json" \
  -d '{
    "userName": "johndoe",
    "email": "john@example.com",
    "password": "SecurePass123!",
    "name": "John",
    "surname": "Doe",
    "phoneNumber": "+1234567890",
    "userType": "Player"
  }'
```

### Important Notes
- User account is created but **inactive** until email is verified
- A confirmation email is sent automatically
- The `emailSent` field in response indicates if email was sent successfully
- User profile is created automatically with default values
- Password must meet security requirements (configured in Identity settings)

---

## 2. Email Verification

### Endpoint
```
POST /api/app/auth/verify-email
```

### Description
Verifies user's email address using the token sent via email. Once verified, the user account becomes active.

### Request Headers
```
Content-Type: application/json
```

### Request Body
```json
{
  "userId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "token": "string"
}
```

#### Field Descriptions
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| userId | GUID | Yes | User's unique identifier from registration response |
| token | string | Yes | Verification token from email link |

### Response

#### Success Response (200)
```json
{
  "success": true,
  "code": "200",
  "message": "Email verified successfully. You can now log in.",
  "data": {
    "verified": true,
    "userId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  }
}
```

#### Error Responses

**Validation Error (400)**
```json
{
  "success": false,
  "code": "400",
  "message": "Validation error details",
  "data": null
}
```

**Invalid Token (400)**
```json
{
  "success": false,
  "code": "400",
  "message": "Invalid or expired token.",
  "data": null
}
```

**User Not Found (404)**
```json
{
  "success": false,
  "code": "404",
  "message": "User not found.",
  "data": null
}
```

**Server Error (429)**
```json
{
  "success": false,
  "code": "429",
  "message": "Unexpected server error.",
  "data": null
}
```

### Flow Diagram
```
User Clicks Email Link
         ↓
Mobile App Extracts userId & token
         ↓
POST /verify-email
         ↓
Validate Input
         ↓
Find User by userId
         ↓
Verify Token
         ↓
Activate User Account
         ↓
Return Success Response
```

### Email Link Format
```
https://your-frontend-domain.com/confirm-email?userId={userId}&token={urlEncodedToken}
```

### Example Request (cURL)
```bash
curl -X POST "https://your-api-domain.com/api/app/auth/verify-email" \
  -H "Content-Type: application/json" \
  -d '{
    "userId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "token": "CfDJ8KxLBKNT..."
  }'
```

### Important Notes
- Token is URL-encoded in the email link
- Backend automatically URL-decodes the token
- After successful verification, user's `IsActive` status is set to `true`
- Token expires after a certain period (configured in Identity settings)

---

## 3. Resend Verification Email

### Endpoint
```
POST /api/app/auth/resend-verification
```

### Description
Resends the email verification link to users who didn't receive or lost the original email.

### Request Headers
```
Content-Type: application/json
```

### Request Body
```json
{
  "email": "user@example.com"
}
```

#### Field Descriptions
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| email | string | Yes | User's registered email address |

### Response

#### Success Response (200) - Email Sent
```json
{
  "success": true,
  "code": "200",
  "message": "Verification email resent successfully.",
  "data": {
    "emailSent": true,
    "alreadyVerified": false
  }
}
```

#### Success Response (200) - Already Verified
```json
{
  "success": true,
  "code": "200",
  "message": "Email already verified.",
  "data": {
    "emailSent": false,
    "alreadyVerified": true
  }
}
```

#### Success Response (200) - User Not Found (Security)
```json
{
  "success": true,
  "code": "200",
  "message": "Email sent (if user exists).",
  "data": {
    "emailSent": true,
    "alreadyVerified": false
  }
}
```

#### Error Responses

**Validation Error (400)**
```json
{
  "success": false,
  "code": "400",
  "message": "Validation error details",
  "data": null
}
```

**Server Error (500)**
```json
{
  "success": false,
  "code": "500",
  "message": "Unexpected server error.",
  "data": null
}
```

### Flow Diagram
```
Mobile App → POST /resend-verification
              ↓
         Validate Email
              ↓
    Find User by Email
              ↓
   Check if Already Verified
              ↓
  Generate New Verification Token
              ↓
    Send Confirmation Email
              ↓
   Return Success Response
```

### Example Request (cURL)
```bash
curl -X POST "https://your-api-domain.com/api/app/auth/resend-verification" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com"
  }'
```

### Important Notes
- For security, the API returns success even if the email doesn't exist
- If email is already verified, `alreadyVerified` will be `true`
- Check `emailSent` field to know if email was successfully sent
- New token invalidates previous verification tokens

---

## 4. User Login

### Endpoint
```
POST /api/app/auth/login
```

### Description
Authenticates a user and returns access and refresh tokens for API authorization.

### Request Headers
```
Content-Type: application/json
```

### Request Body
```json
{
  "userNameOrEmail": "string",
  "password": "string"
}
```

#### Field Descriptions
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| userNameOrEmail | string | Yes | Username or email address |
| password | string | Yes | User's password |

### Response

#### Success Response (200)
```json
{
  "success": true,
  "code": "200",
  "message": "Login successful.",
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expiresIn": 3600,
    "tokenType": "Bearer",
    "refreshToken": "refresh_token_value",
    "emailNotVerified": false
  }
}
```

#### Error Responses

**Invalid Credentials (401)**
```json
{
  "success": false,
  "code": "401",
  "message": "Invalid username or email.",
  "data": null
}
```

**Invalid Password (401)**
```json
{
  "success": false,
  "code": "401",
  "message": "Invalid password.",
  "data": null
}
```

**Email Not Verified (403)**
```json
{
  "success": false,
  "code": "403",
  "message": "Email not verified.",
  "data": {
    "emailNotVerified": true
  }
}
```

**Server Error (429)**
```json
{
  "success": false,
  "code": "429",
  "message": "Unexpected server error.",
  "data": null
}
```

### Flow Diagram
```
Mobile App → POST /login
              ↓
    Find User by Username/Email
              ↓
       Verify Password
              ↓
   Check Email Confirmed
              ↓
  Generate Access Token (1 hour)
              ↓
 Generate Refresh Token (24 hours)
              ↓
    Return Tokens
```

### Example Request (cURL)
```bash
curl -X POST "https://your-api-domain.com/api/app/auth/login" \
  -H "Content-Type: application/json" \
  -d '{
    "userNameOrEmail": "johndoe",
    "password": "SecurePass123!"
  }'
```

### Using the Access Token
After successful login, include the access token in subsequent API requests:

```
Authorization: Bearer {accessToken}
```

Example:
```bash
curl -X GET "https://your-api-domain.com/api/app/user/profile" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

### Important Notes
- Access token expires in 1 hour (3600 seconds)
- Refresh token expires in 24 hours
- User must verify email before logging in
- Store tokens securely on the mobile device
- Use refresh token to get new access token when expired

---

## 5. User Logout

### Endpoint
```
POST /api/app/auth/logout
```

### Description
Logs out the user by revoking the refresh token.

### Request Headers
```
Content-Type: application/json
Authorization: Bearer {accessToken}
```

### Request Body
```json
{
  "refreshToken": "string"
}
```

#### Field Descriptions
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| refreshToken | string | Yes | The refresh token to revoke |

### Response

#### Success Response (204)
```
No Content
```

#### Error Responses

**Validation Error (400)**
```json
{
  "message": "Validation error details"
}
```

**Server Error (500)**
```json
{
  "message": "Unexpected server error during logout."
}
```

### Flow Diagram
```
Mobile App → POST /logout (with Bearer token)
              ↓
      Validate Request
              ↓
   Find Refresh Token
              ↓
    Revoke Token
              ↓
  Return 204 No Content
```

### Example Request (cURL)
```bash
curl -X POST "https://your-api-domain.com/api/app/auth/logout" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -d '{
    "refreshToken": "refresh_token_value"
  }'
```

### Important Notes
- Requires valid access token in Authorization header
- Refresh token is revoked and cannot be used again
- Clear tokens from mobile device storage after logout
- Returns 204 No Content on success (no response body)

---

## 6. Request Password Reset

### Endpoint
```
POST /api/app/auth/request-password-reset
```

### Description
Initiates the password reset process by sending a reset link to the user's email.

### Request Headers
```
Content-Type: application/json
```

### Request Body
```json
{
  "email": "user@example.com"
}
```

#### Field Descriptions
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| email | string | Yes | User's registered email address |

### Response

#### Success Response (200)
```json
{
  "success": true,
  "code": "200",
  "message": "If an account with that email exists, a reset link was sent.",
  "data": {
    "emailSent": true
  }
}
```

#### Error Responses

**Validation Error (400)**
```json
{
  "success": false,
  "code": "400",
  "message": "Validation error details",
  "data": null
}
```

**Server Error (429)**
```json
{
  "success": false,
  "code": "429",
  "message": "Unexpected server error.",
  "data": null
}
```

### Flow Diagram
```
Mobile App → POST /request-password-reset
              ↓
       Validate Email
              ↓
    Find User by Email
              ↓
 Generate Password Reset Token
              ↓
   Send Reset Link Email
              ↓
Return Generic Success Response
```

### Email Link Format
```
https://localhost:4200/reset-password?token={urlEncodedToken}
```

### Example Request (cURL)
```bash
curl -X POST "https://your-api-domain.com/api/app/auth/request-password-reset" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com"
  }'
```

### Important Notes
- For security, API returns success even if email doesn't exist
- Check `emailSent` field to confirm email was sent
- Reset token has expiration time (configured in Identity settings)
- User will receive an email with a reset link

---

## 7. Confirm Password Reset

### Endpoint
```
POST /api/app/auth/reset-password-confirm
```

### Description
Completes the password reset process using the token from the email.

### Request Headers
```
Content-Type: application/json
```

### Request Body
```json
{
  "token": "userId:resetToken",
  "newPassword": "string"
}
```

#### Field Descriptions
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| token | string | Yes | Reset token from email (format: "userId:token") |
| newPassword | string | Yes | New password meeting security requirements |

### Response

#### Success Response (200)
```json
{
  "success": true,
  "code": "200",
  "message": "Password reset successfully.",
  "data": {
    "reset": true
  }
}
```

#### Error Responses

**Validation Error (400)**
```json
{
  "success": false,
  "code": "400",
  "message": "Validation error details",
  "data": null
}
```

**Invalid Token Format (400)**
```json
{
  "success": false,
  "code": "400",
  "message": "Invalid token format.",
  "data": null
}
```

**Invalid Token/User Not Found (400)**
```json
{
  "success": false,
  "code": "400",
  "message": "Invalid token or user not found.",
  "data": null
}
```

**Password Reset Failed (400)**
```json
{
  "success": false,
  "code": "400",
  "message": "Password reset error details",
  "data": null
}
```

**Server Error (410)**
```json
{
  "success": false,
  "code": "410",
  "message": "Unexpected server error.",
  "data": null
}
```

### Flow Diagram
```
User Clicks Reset Link
         ↓
Mobile App Extracts Token
         ↓
POST /reset-password-confirm
         ↓
    Validate Input
         ↓
   Parse Token (userId:token)
         ↓
    Find User by ID
         ↓
  URL Decode Token
         ↓
   Reset Password
         ↓
Return Success Response
```

### Token Format
The token parameter should be in the format: `userId:resetToken`

Example: `3fa85f64-5717-4562-b3fc-2c963f66afa6:CfDJ8KxLBKNT...`

### Example Request (cURL)
```bash
curl -X POST "https://your-api-domain.com/api/app/auth/reset-password-confirm" \
  -H "Content-Type: application/json" \
  -d '{
    "token": "3fa85f64-5717-4562-b3fc-2c963f66afa6:CfDJ8KxLBKNT...",
    "newPassword": "NewSecurePass123!"
  }'
```

### Important Notes
- Token must be in format "userId:resetToken"
- Token is URL-decoded automatically by backend
- New password must meet security requirements
- Token expires after configured time period
- After successful reset, user can login with new password

---

## Error Codes Reference

| Code | Description | Typical Cause |
|------|-------------|---------------|
| 200 | Success | Request completed successfully |
| 204 | No Content | Logout successful |
| 400 | Bad Request | Validation error or invalid input |
| 401 | Unauthorized | Invalid credentials |
| 403 | Forbidden | Email not verified |
| 404 | Not Found | User not found |
| 409 | Conflict | Duplicate email or username |
| 410 | Gone | Resource expired or unavailable |
| 429 | Too Many Requests | Rate limit or server error (reused code) |
| 500 | Server Error | Unexpected server error |

---

## Complete Authentication Flow

### Registration to Login Flow
```
1. User Registration
   ↓
2. Email Sent with Verification Link
   ↓
3. User Clicks Verification Link
   ↓
4. Email Verification (Account Activated)
   ↓
5. User Can Now Login
   ↓
6. Receive Access & Refresh Tokens
   ↓
7. Use Access Token for API Calls
   ↓
8. When Access Token Expires, Use Refresh Token
   ↓
9. Logout (Revoke Refresh Token)
```

### Password Reset Flow
```
1. User Forgets Password
   ↓
2. Request Password Reset
   ↓
3. Email Sent with Reset Link
   ↓
4. User Clicks Reset Link
   ↓
5. Confirm Password Reset with New Password
   ↓
6. Password Updated
   ↓
7. User Can Login with New Password
```

---

## Best Practices for Mobile Developers

### 1. Token Storage
- Store tokens securely using platform-specific secure storage (Keychain on iOS, KeyStore on Android)
- Never store tokens in plain text or shared preferences
- Clear tokens on logout

### 2. Error Handling
- Always check the `success` field in responses
- Display appropriate error messages based on `code` and `message`
- Handle network errors gracefully

### 3. Token Refresh
- Implement automatic token refresh when access token expires
- Store both access and refresh tokens
- Handle refresh token expiration by redirecting to login

### 4. Email Verification
- Implement deep linking to handle email verification links
- Show appropriate UI for unverified accounts
- Provide easy access to resend verification email

### 5. User Experience
- Show loading indicators during API calls
- Provide clear feedback for all operations
- Handle offline scenarios appropriately
- Validate input before sending to API

### 6. Security
- Use HTTPS for all API calls
- Implement certificate pinning if possible
- Don't log sensitive information (passwords, tokens)
- Implement biometric authentication for better UX

---

## Testing Credentials

For testing purposes, you can use these sample payloads:

### Register Test User
```json
{
  "userName": "testplayer",
  "email": "testplayer@example.com",
  "password": "Test@1234",
  "name": "Test",
  "surname": "Player",
  "phoneNumber": "+1234567890",
  "userType": "Player"
}
```

### Login Test User
```json
{
  "userNameOrEmail": "testplayer",
  "password": "Test@1234"
}
```

---

## Support and Contact

For API issues or questions:
- **Email**: support@idoplay.com
- **Documentation**: https://docs.idoplay.com
- **API Status**: https://status.idoplay.com

---

## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2025-11-19 | Initial documentation |

---

## Additional Resources

- [ABP Framework Documentation](https://docs.abp.io/)
- [OpenIddict Documentation](https://documentation.openiddict.com/)
- [ASP.NET Identity Documentation](https://docs.microsoft.com/en-us/aspnet/core/security/authentication/identity)

