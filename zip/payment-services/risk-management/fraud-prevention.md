---
title: Fraud Prevention Policies and Procedures
scope: domain
domain: risk-management
type: policy
authority: high
last_updated: 2026-02-03T10:00:00Z
summary: "Fraud prevention policies, detection rules, velocity limits, and investigation procedures"
keywords: ["fraud", "suspicious-activity", "velocity-limits", "device-fingerprinting", "behavioral-analysis"]
source_url: https://company.lark.com/docx/fraud-prevention
---

# Fraud Prevention Policies and Procedures

## Purpose

This document defines fraud prevention policies, detection mechanisms, velocity limits, and investigation procedures to protect both customers and the business from fraudulent transactions.

## Fraud Detection Mechanisms

### Real-Time Detection
- **Risk Scoring**: Every transaction scored in real-time (< 50ms)
- **Automated Actions**: Auto-decline for very high risk scores (801-1000)
- **3DS Challenge**: Require 3D Secure for medium-high risk (601-800)
- **Manual Review**: Flag high-risk transactions for review

### Behavioral Analysis
- **Purchase Patterns**: Detect deviations from normal customer behavior
- **Time Patterns**: Flag unusual transaction times (e.g., 3 AM purchases for daytime customers)
- **Product Patterns**: Flag purchases inconsistent with customer history
- **Amount Patterns**: Detect unusual spending amounts or patterns

### Device Fingerprinting
- **Device Matching**: Match transactions to known fraudster devices
- **Device Clustering**: Group transactions from same device across accounts
- **New Device Detection**: Flag first-time device usage for high-value transactions
- **Device Reputation**: Maintain device reputation scores

## Velocity Limits

### Transaction Velocity
- **Standard Limit**: 10 transactions per 5-minute window
- **VIP Limit**: 20 transactions per 5-minute window (Gold tier+)
- **Action**: Exceeding limit triggers risk review or temporary block

### Amount Velocity
- **Hourly Limit**: $5,000 per hour per account
- **Daily Limit**: $25,000 per day per account
- **Monthly Limit**: $100,000 per month per account
- **Action**: Exceeding limit requires additional verification

### Card Velocity
- **Same Card**: Maximum 5 uses per hour
- **Action**: Additional uses require 3DS authentication
- **Exception**: Subscriptions and recurring payments exempt

### Geographic Velocity
- **Distance Check**: Transactions > 1000km apart within 1 hour flagged
- **Country Changes**: Multiple countries within 24 hours flagged
- **Action**: Require additional authentication or manual review

## Suspicious Activity Indicators

### High-Risk Indicators
- Multiple failed payment attempts with different cards
- Rapid card testing (small amounts, many cards)
- Transactions from known fraudster IPs or devices
- Mismatch between billing and shipping addresses
- Use of disposable email addresses

### Medium-Risk Indicators
- First-time customer with high-value transaction
- Transaction from high-risk country
- Use of VPN or proxy services
- Unusual time of day for customer
- New payment method for existing customer

## Investigation Procedures

### Automated Investigation
- **High-Risk Transactions**: Automatically flagged for review
- **Review Queue**: Transactions reviewed within 2 hours (business hours)
- **Evidence Collection**: System collects device fingerprint, IP, transaction history
- **Decision**: Approve, decline, or escalate to fraud team

### Manual Investigation
- **Escalation Criteria**: Very high risk scores, pattern matches, customer reports
- **Investigation Timeline**: 24-48 hours for complex cases
- **Evidence Required**: Transaction details, customer communication, device history
- **Outcome**: Approve transaction, decline transaction, or block account

## Account Protection

### Temporary Blocks
- **Trigger**: Multiple high-risk transactions or suspicious patterns
- **Duration**: 24 hours initially, extendable with review
- **Customer Notification**: Email notification with reason and appeal process
- **Appeal Process**: Customer can appeal via support with verification

### Permanent Blocks
- **Trigger**: Confirmed fraud, chargeback abuse, or policy violations
- **Process**: Requires fraud team approval
- **Notification**: Customer notified with reason (if legally required)
- **Appeal**: Limited appeal process for permanent blocks

## Reporting and Monitoring

### Fraud Metrics
- **Fraud Rate**: Target < 0.1% of transaction volume
- **False Positive Rate**: Target < 2% of declined transactions
- **Detection Rate**: Target > 90% of fraud detected before completion
- **Review Time**: Average review time < 2 hours

### Regular Reviews
- **Daily**: Review high-risk transactions and patterns
- **Weekly**: Review fraud metrics and model performance
- **Monthly**: Review and update fraud rules and thresholds
- **Quarterly**: Review and update ML models

## Code Path Mapping

- `src/risk/detection/` - Fraud detection logic
- `src/risk/investigation/` - Investigation workflows
- `src/risk/blocking/` - Account blocking and unblocking
- `src/risk/reporting/` - Fraud metrics and reporting
