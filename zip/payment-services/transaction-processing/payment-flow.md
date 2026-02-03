---
title: Payment Flow and Checkout Process
scope: domain
domain: transaction-processing
type: guide
authority: high
last_updated: 2026-02-03T10:00:00Z
summary: "End-to-end payment flow from checkout initiation through settlement, including 3D Secure and tokenization"
keywords: ["checkout", "payment-method", "3DS", "tokenization", "PCI-compliance", "payment-intent"]
source_url: https://company.lark.com/docx/payment-flow
---

# Payment Flow and Checkout Process

## Overview

This document describes the complete payment flow from when a customer initiates checkout through final settlement, including payment method selection, 3D Secure authentication, and tokenization for future payments.

## Payment Flow Stages

### Stage 1: Checkout Initiation
1. Customer adds items to cart and proceeds to checkout
2. System creates payment intent with amount and currency
3. Payment intent stored with status: `CREATED`
4. Customer selects payment method (card, wallet, bank transfer)

### Stage 2: Payment Method Processing

#### Card Payments
- **Card Input**: Customer enters card details (handled by PCI-compliant iframe)
- **Tokenization**: Card details tokenized immediately, never stored in plaintext
- **Validation**: Card number, expiry, CVV validated client-side
- **3D Secure**: Triggered for transactions > $100 or high-risk countries

#### Digital Wallets
- **Wallet Selection**: Customer chooses wallet (Apple Pay, Google Pay, PayPal)
- **Wallet SDK**: Redirect to wallet provider for authentication
- **Callback Handling**: Receive payment token from wallet provider

### Stage 3: 3D Secure Authentication

#### When 3DS is Required
- Transactions over $100 USD
- High-risk countries (configurable list)
- Suspicious transaction patterns
- Customer preference (if enabled)

#### 3DS Flow
1. **Challenge Request**: Send authentication request to card issuer
2. **Customer Challenge**: Customer completes authentication (SMS, app, password)
3. **Authentication Result**: Receive success/failure from issuer
4. **Transaction Continuation**: Proceed with authenticated payment or decline

### Stage 4: Authorization

#### Authorization Request
- **Gateway Call**: Send authorization request to payment gateway
- **Timeout**: 30-second timeout for gateway response
- **Retry Logic**: Automatic retry on network errors (max 2 retries)

#### Authorization Response Handling
- **Success**: Authorize transaction, update payment intent to `AUTHORIZED`
- **Decline**: Show decline reason to customer, allow retry with different method
- **Pending**: Wait for webhook notification for final status

### Stage 5: Settlement

#### Immediate Settlement
- **Standard Cards**: Settled immediately (authorization + capture in one call)
- **Digital Wallets**: Settled immediately upon wallet confirmation

#### Delayed Settlement
- **Pre-authorization**: Authorize now, capture later (e.g., hotel bookings)
- **Capture Window**: Must capture within 7 days or authorization expires
- **Partial Capture**: Support partial capture for split shipments

## Tokenization

### Purpose
- **PCI Compliance**: Avoid storing card numbers
- **Recurring Payments**: Enable one-click payments for subscriptions
- **Customer Convenience**: Save payment methods for faster checkout

### Token Storage
- **Vault Service**: Tokens stored in PCI-compliant vault
- **Customer Association**: Tokens linked to customer account
- **Expiration**: Tokens invalidated when card expires or customer revokes

### Token Usage
- **Payment Intent**: Use token instead of card details
- **Validation**: Validate token before processing
- **Error Handling**: Handle expired or invalid tokens gracefully

## Error Handling

### Payment Declined
- **Insufficient Funds**: Suggest alternative payment method
- **Card Expired**: Prompt customer to update card
- **3DS Failed**: Allow retry or alternative payment method
- **Gateway Error**: Retry with exponential backoff

### Timeout Handling
- **Gateway Timeout**: Treat as pending, wait for webhook
- **3DS Timeout**: Cancel authentication, allow retry
- **Customer Timeout**: Expire payment intent after 15 minutes

## Code Path Mapping

- `src/checkout/` - Checkout initiation and payment intent
- `src/payment/gateway/3ds/` - 3D Secure handling
- `src/payment/tokenization/` - Token creation and management
- `src/payment/settlement/` - Authorization and capture logic
