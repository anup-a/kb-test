---
title: Authentication Security Standards
scope: domain
domain: authentication
type: policy
authority: high
last_updated: 2026-02-03T10:00:00Z
summary: "Authentication security standards including password policies, brute-force protection, and account security measures"
keywords: ["password-policy", "brute-force-protection", "account-lockout", "session-timeout", "password-reset"]
source_url: https://company.lark.com/docx/auth-security
---

# Authentication Security Standards

## Purpose

This document defines security standards for user authentication, including password policies, brute-force protection mechanisms, account lockout procedures, and session management policies.

## Password Policy

### Password Requirements
- **Minimum Length**: 12 characters
- **Maximum Length**: 128 characters
- **Character Types**: Must include:
  - At least one uppercase letter (A-Z)
  - At least one lowercase letter (a-z)
  - At least one number (0-9)
  - At least one special character (!@#$%^&*)
- **Common Passwords**: Cannot use passwords from top 10,000 common passwords list
- **Password History**: Cannot reuse any of the last 5 passwords

### Password Storage
- **Hashing Algorithm**: bcrypt with cost factor 12
- **Salt**: Unique salt per password (automatically handled by bcrypt)
- **Plaintext Storage**: NEVER store passwords in plaintext
- **Password Transmission**: Always over HTTPS/TLS

## Brute Force Protection

### Failed Login Attempts
- **Attempt Limit**: 5 failed login attempts
- **Lockout Duration**: 30 minutes after 5 failed attempts
- **Progressive Lockout**: 
  - 5 failures: 30-minute lockout
  - 10 failures: 2-hour lockout
  - 15 failures: 24-hour lockout
- **Reset**: Lockout resets after successful login or manual admin unlock

### Detection Mechanisms
- **IP-Based Tracking**: Track failed attempts per IP address
- **Account-Based Tracking**: Track failed attempts per account
- **Rate Limiting**: Limit login attempts to 10 per minute per IP
- **CAPTCHA**: Require CAPTCHA after 3 failed attempts

### Notification
- **Email Alert**: User notified via email after 3 failed attempts
- **Security Alert**: User notified of successful login from new device/location
- **Admin Notification**: Admin notified after 10 failed attempts on any account

## Account Lockout

### Automatic Lockout
- **Trigger**: 5 consecutive failed login attempts
- **Duration**: 30 minutes (first offense)
- **Notification**: Email sent to user with unlock instructions
- **Unlock**: Automatic unlock after duration or manual admin unlock

### Manual Lockout
- **Admin Action**: Admins can manually lock accounts
- **Reason Required**: Admin must provide reason for lockout
- **Audit Log**: All lockouts logged with timestamp and reason
- **Notification**: User notified of manual lockout with reason

### Account Recovery
- **Unlock Request**: User can request unlock via support
- **Identity Verification**: User must verify identity to unlock
- **Time Limit**: Unlock requests processed within 4 hours
- **Appeal Process**: Users can appeal permanent lockouts

## Session Management

### Session Timeout
- **Inactivity Timeout**: 15 minutes of inactivity
- **Absolute Timeout**: 8 hours maximum session duration
- **Token Expiration**: Access tokens expire after 15 minutes
- **Refresh Window**: Refresh tokens valid for 30 days

### Concurrent Sessions
- **Limit**: Maximum 5 concurrent sessions per user
- **Enforcement**: New login invalidates oldest session if limit reached
- **Device Tracking**: Track sessions by device fingerprint
- **Session List**: Users can view and revoke active sessions

### Session Security
- **HTTPS Only**: All sessions require HTTPS
- **Secure Cookies**: httpOnly, secure, sameSite: strict
- **Token Rotation**: Refresh tokens rotated on each use
- **Revocation**: Immediate revocation on logout or security event

## Password Reset

### Reset Request
- **Rate Limiting**: Maximum 3 reset requests per hour per email
- **Token Generation**: Cryptographically random token (256 bits)
- **Token Expiration**: Reset token expires in 1 hour
- **Single Use**: Token invalidated after successful reset

### Reset Process
1. User requests password reset via email
2. System generates reset token and sends email
3. User clicks link with token
4. User enters new password (validated against policy)
5. Password updated, token invalidated, user logged out of all sessions

### Security Measures
- **Email Verification**: Reset link sent only to registered email
- **No Confirmation**: System does not confirm if email exists (prevents enumeration)
- **Session Invalidation**: All active sessions invalidated after reset
- **Audit Logging**: All password resets logged

## Account Security Features

### Login Notifications
- **New Device**: Email notification when logging in from new device
- **New Location**: Email notification when logging in from new location
- **Suspicious Activity**: Alert for login from known VPN or proxy
- **Unusual Time**: Alert for login at unusual time for user

### Security Recommendations
- **MFA Encouragement**: Prompt users to enable MFA
- **Password Strength**: Show password strength meter
- **Security Dashboard**: Users can view login history and security events
- **Security Tips**: Provide security best practices to users

## Code Path Mapping

- `src/auth/password/` - Password policy enforcement
- `src/auth/brute-force/` - Brute force protection
- `src/auth/lockout/` - Account lockout logic
- `src/auth/session/` - Session timeout and management
- `src/auth/reset/` - Password reset flow
