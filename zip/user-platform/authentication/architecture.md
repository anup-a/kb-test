---
title: Authentication System Architecture
scope: domain
domain: authentication
type: architecture
authority: high
last_updated: 2026-02-03T10:00:00Z
summary: "Authentication system architecture with OAuth2/OIDC flows, JWT handling, and multi-factor authentication"
keywords: ["OAuth2", "OIDC", "JWT", "session-management", "refresh-tokens", "MFA", "password-hashing"]
source_url: https://company.lark.com/docx/auth-architecture
---

# Authentication System Architecture

## Overview

The authentication system provides secure user authentication using OAuth2/OIDC protocols, JWT tokens for stateless sessions, and multi-factor authentication for enhanced security. It supports both traditional username/password and modern OAuth providers.

## Authentication Methods

### Username/Password Authentication
- **Password Hashing**: bcrypt with cost factor 12
- **Password Validation**: Minimum 12 characters, complexity requirements
- **Brute Force Protection**: Account lockout after 5 failed attempts
- **Password Reset**: Secure token-based password reset flow

### OAuth2/OIDC Providers
- **Supported Providers**: Google, Microsoft, GitHub, Apple
- **Authorization Flow**: Authorization Code flow with PKCE
- **Token Exchange**: Exchange authorization code for access/ID tokens
- **User Profile**: Extract user profile from ID token claims

### Multi-Factor Authentication (MFA)
- **TOTP**: Time-based one-time passwords (Google Authenticator, Authy)
- **SMS**: SMS-based verification codes
- **Email**: Email-based verification codes
- **Backup Codes**: One-time backup codes for account recovery

## Token Management

### Access Tokens (JWT)
- **Format**: JWT with RS256 signature
- **Expiration**: 15 minutes
- **Claims**: User ID, email, roles, permissions, issued-at, expiration
- **Storage**: Client-side (localStorage or httpOnly cookie)

### Refresh Tokens
- **Format**: Cryptographically random token (256 bits)
- **Expiration**: 30 days
- **Storage**: httpOnly cookie (secure, sameSite: strict)
- **Rotation**: New refresh token issued on each use

### Token Refresh Flow
```
1. Access token expires
2. Client sends refresh token to /auth/refresh
3. Server validates refresh token
4. Server issues new access token + refresh token
5. Old refresh token invalidated (token rotation)
```

## Session Management

### Stateless Sessions
- **JWT-Based**: No server-side session storage
- **Scalability**: Enables horizontal scaling without session affinity
- **Performance**: No database lookups for session validation

### Session Security
- **HTTPS Only**: All tokens transmitted over HTTPS
- **SameSite Cookies**: Prevent CSRF attacks
- **Token Revocation**: Refresh token revocation list (Redis)
- **Concurrent Sessions**: Limit to 5 concurrent sessions per user

## OAuth2/OIDC Flow

### Authorization Request
```
GET /oauth/authorize?
  client_id={client_id}
  &redirect_uri={redirect_uri}
  &response_type=code
  &scope=openid profile email
  &state={random_state}
  &code_challenge={pkce_challenge}
  &code_challenge_method=S256
```

### Token Exchange
```
POST /oauth/token
  grant_type=authorization_code
  &code={auth_code}
  &redirect_uri={redirect_uri}
  &client_id={client_id}
  &code_verifier={pkce_verifier}
```

### ID Token Validation
- **Signature Verification**: Verify JWT signature using provider's public key
- **Claims Validation**: Verify issuer, audience, expiration, nonce
- **Token Freshness**: Reject tokens older than 5 minutes

## Password Security

### Password Hashing
- **Algorithm**: bcrypt with cost factor 12
- **Salt**: Unique salt per password (handled by bcrypt)
- **Verification**: Constant-time comparison to prevent timing attacks

### Password Policy
- **Minimum Length**: 12 characters
- **Complexity**: At least one uppercase, lowercase, number, special character
- **Common Passwords**: Reject top 10,000 common passwords
- **Password History**: Cannot reuse last 5 passwords

### Password Reset
- **Reset Token**: Cryptographically random token (256 bits)
- **Expiration**: Token expires in 1 hour
- **Single Use**: Token invalidated after use
- **Email Notification**: User notified of password reset request

## MFA Implementation

### TOTP Setup
1. Generate shared secret
2. Display QR code with secret
3. User scans with authenticator app
4. Verify initial code to confirm setup
5. Store encrypted secret in database

### MFA Verification
- **Required For**: Admin accounts, high-value operations, new devices
- **Verification Window**: 30-second window for TOTP codes
- **Backup Codes**: 10 one-time backup codes generated on setup
- **Recovery**: Account recovery process if MFA device lost

## Code Path Mapping

- `src/auth/oauth/` - OAuth2/OIDC implementation
- `src/auth/jwt/` - JWT token generation and validation
- `src/auth/password/` - Password hashing and validation
- `src/auth/mfa/` - Multi-factor authentication
- `src/auth/session/` - Session management
