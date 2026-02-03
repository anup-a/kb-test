---
title: Data Privacy and GDPR Compliance
scope: domain
domain: user-management
type: policy
authority: critical
last_updated: 2026-02-03T10:00:00Z
summary: "Data privacy policies, GDPR compliance, user rights, data retention, and consent management"
keywords: ["GDPR", "data-retention", "right-to-deletion", "data-export", "consent-management", "PII-handling"]
source_url: https://company.lark.com/docx/data-privacy
---

# Data Privacy and GDPR Compliance

## Purpose

This document outlines data privacy policies and GDPR (General Data Protection Regulation) compliance requirements for handling user personal data. All user data operations must comply with GDPR and other applicable privacy regulations.

## GDPR Principles

### Lawfulness, Fairness, and Transparency
- **Legal Basis**: Process personal data only with legal basis (consent, contract, legal obligation)
- **Transparency**: Clearly inform users about data processing
- **Privacy Policy**: Maintain up-to-date privacy policy accessible to users
- **Data Minimization**: Collect only data necessary for purpose

### Purpose Limitation
- **Specific Purpose**: Collect data for specific, explicit purposes
- **No Secondary Use**: Do not use data for purposes other than stated
- **Purpose Documentation**: Document purpose for each data collection
- **User Consent**: Obtain consent for any secondary uses

### Data Minimization
- **Necessary Data**: Collect only data necessary for stated purpose
- **Avoid Over-Collection**: Do not collect "nice to have" data
- **Regular Review**: Review data collection practices regularly
- **Data Cleanup**: Remove unnecessary data periodically

## User Rights (GDPR Article 15-22)

### Right to Access (Article 15)
- **Data Export**: Provide users with copy of all personal data
- **Format**: Machine-readable format (JSON, CSV)
- **Timeline**: Respond within 30 days (can extend to 60 days)
- **Scope**: Include all data, metadata, and processing history

### Right to Rectification (Article 16)
- **Correction**: Allow users to correct inaccurate data
- **Update Process**: Simple process for users to update data
- **Verification**: Verify corrections when necessary
- **Notification**: Notify third parties of corrections when required

### Right to Erasure (Article 17 - "Right to be Forgotten")
- **Deletion Request**: Users can request account deletion
- **Timeline**: Process within 30 days
- **Data Removal**: Remove all personal data (with exceptions)
- **Exceptions**: Legal obligations may require data retention

### Right to Restrict Processing (Article 18)
- **Restriction Request**: Users can request processing restriction
- **Compliance**: Stop processing except storage
- **Notification**: Notify user before lifting restriction
- **Duration**: Maintain restriction until resolved

### Right to Data Portability (Article 20)
- **Export Format**: Structured, commonly used format (JSON)
- **Transfer**: Allow transfer to another service provider
- **Scope**: Data provided by user or generated through user activity
- **Timeline**: Provide within 30 days

### Right to Object (Article 21)
- **Objection**: Users can object to processing for legitimate interests
- **Marketing**: Users can opt-out of marketing communications
- **Compliance**: Stop processing unless compelling legitimate grounds
- **Notification**: Inform users of their right to object

## Data Retention

### Retention Periods
- **Active Accounts**: Retain data while account active
- **Deleted Accounts**: Retain for 30 days (soft delete period)
- **Audit Logs**: Retain for 7 years (legal requirement)
- **Financial Records**: Retain for 7 years (tax/legal requirement)

### Deletion Process
- **Soft Delete**: Mark as deleted, hide from system (30 days)
- **Anonymization**: Anonymize PII after soft delete period
- **Hard Delete**: Permanently delete after retention period
- **Backup Cleanup**: Remove from backups within 90 days

### Exceptions to Deletion
- **Legal Obligations**: Retain if required by law
- **Legal Claims**: Retain if needed for legal proceedings
- **Fraud Prevention**: Retain if needed for fraud investigation
- **Public Interest**: Retain if in public interest

## Consent Management

### Consent Requirements
- **Explicit Consent**: Require explicit opt-in (no pre-checked boxes)
- **Granular Consent**: Separate consent for different purposes
- **Easy Withdrawal**: Easy process to withdraw consent
- **Consent Records**: Maintain records of consent (who, when, what)

### Consent Types
- **Marketing Communications**: Separate consent for email/SMS marketing
- **Analytics**: Consent for analytics and tracking
- **Third-Party Sharing**: Consent for sharing with third parties
- **Cookies**: Consent for non-essential cookies

### Consent Withdrawal
- **Process**: Simple one-click withdrawal process
- **Effect**: Stop processing immediately upon withdrawal
- **Notification**: Confirm withdrawal to user
- **Data Retention**: Retain consent records for compliance

## Data Processing Records

### Processing Activities (Article 30)
- **Documentation**: Maintain records of processing activities
- **Contents**: Purpose, data categories, recipients, retention periods
- **Updates**: Update records when processing changes
- **Access**: Make available to supervisory authority on request

### Data Breach Notification
- **Detection**: Detect breaches within 72 hours
- **Assessment**: Assess risk to individuals
- **Notification**: Notify supervisory authority within 72 hours
- **User Notification**: Notify users if high risk to rights and freedoms

## Third-Party Data Sharing

### Data Processors
- **Contracts**: Data processing agreements with all processors
- **Compliance**: Ensure processors comply with GDPR
- **Audits**: Regular audits of processor compliance
- **Sub-processors**: Require notification of sub-processor changes

### Data Transfers
- **Adequacy Decisions**: Transfer to countries with adequacy decisions
- **Safeguards**: Use Standard Contractual Clauses (SCCs) for transfers
- **Documentation**: Document all international transfers
- **User Notification**: Inform users of international transfers

## Code Path Mapping

- `src/user/privacy/export/` - Data export functionality
- `src/user/privacy/deletion/` - Account deletion and data erasure
- `src/user/privacy/consent/` - Consent management
- `src/user/privacy/breach/` - Data breach notification
- `src/user/privacy/records/` - Processing activity records
