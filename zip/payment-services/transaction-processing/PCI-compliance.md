---
title: PCI-DSS Compliance Requirements
scope: business
domain: shared
type: policy
authority: critical
last_updated: 2026-02-03T10:00:00Z
summary: "PCI-DSS compliance requirements, data handling standards, and security controls for cardholder data"
keywords: ["PCI-DSS", "card-data", "encryption", "tokenization", "secure-storage", "compliance-audit"]
source_url: https://company.lark.com/docx/pci-compliance
---

# PCI-DSS Compliance Requirements

## Overview

This document outlines PCI-DSS (Payment Card Industry Data Security Standard) compliance requirements for handling cardholder data. All systems processing, storing, or transmitting card data must comply with PCI-DSS Level 1 requirements.

## Cardholder Data Handling

### What is Cardholder Data?
- **Primary Account Number (PAN)**: The card number
- **Cardholder Name**: Name on the card
- **Expiration Date**: Card expiry date
- **Service Code**: 3-digit code on card (if stored)
- **Sensitive Authentication Data**: CVV, PIN, magnetic stripe data

### Data Storage Rules
- **PAN Storage**: Can be stored if encrypted and tokenized
- **CVV Storage**: NEVER store CVV after authorization
- **PIN Storage**: NEVER store PIN under any circumstances
- **Magnetic Stripe**: NEVER store full magnetic stripe data

### Encryption Requirements
- **Encryption at Rest**: AES-256 encryption for stored card data
- **Encryption in Transit**: TLS 1.2+ for all card data transmission
- **Key Management**: Encryption keys stored in HSM (Hardware Security Module)
- **Key Rotation**: Encryption keys rotated annually or upon compromise

## Tokenization

### Tokenization Strategy
- **Immediate Tokenization**: Card data tokenized immediately upon receipt
- **Vault Storage**: Tokens stored in PCI-compliant token vault
- **Token Format**: Tokens use format preserving encryption (FPE)
- **Detokenization**: Only authorized systems can detokenize (with audit logging)

### Token Usage
- **Payment Processing**: Use tokens instead of PANs for transactions
- **Recurring Payments**: Store tokens for subscription payments
- **Customer Service**: Use tokens for customer lookup (no PAN access)
- **Analytics**: Use tokens for analytics (no PAN in analytics systems)

## Network Security

### Network Segmentation
- **Cardholder Data Environment (CDE)**: Isolated network segment
- **Firewall Rules**: Strict firewall rules, default deny
- **Access Control**: Only authorized systems can access CDE
- **Monitoring**: 24/7 network monitoring and intrusion detection

### Network Requirements
- **DMZ**: Card processing systems in DMZ with strict controls
- **VPN**: VPN required for remote access to CDE
- **Wireless**: No wireless networks in CDE
- **Network Scanning**: Quarterly vulnerability scans

## Access Control

### Authentication
- **Multi-Factor Authentication**: Required for all CDE access
- **Password Policy**: Strong passwords (12+ characters, complexity)
- **Account Management**: Regular account reviews, disable unused accounts
- **Session Management**: 15-minute inactivity timeout

### Authorization
- **Least Privilege**: Minimum access required for job function
- **Role-Based Access**: Access based on job role and responsibilities
- **Access Reviews**: Quarterly access reviews
- **Privileged Access**: Additional controls for privileged accounts

## Monitoring and Logging

### Logging Requirements
- **All Access**: Log all access to cardholder data
- **Log Retention**: Retain logs for 1 year (minimum)
- **Log Protection**: Encrypt and protect logs from tampering
- **Log Review**: Daily review of security logs

### Monitoring
- **Intrusion Detection**: IDS/IPS monitoring CDE network
- **File Integrity**: Monitor critical files for unauthorized changes
- **Alerting**: Real-time alerts for suspicious activity
- **Incident Response**: 24/7 security operations center

## Vulnerability Management

### Vulnerability Scanning
- **Internal Scans**: Quarterly internal vulnerability scans
- **External Scans**: Quarterly external scans by ASV (Approved Scanning Vendor)
- **Penetration Testing**: Annual penetration testing
- **Remediation**: Critical vulnerabilities remediated within 30 days

### Patch Management
- **Security Patches**: Apply security patches within 30 days
- **Critical Patches**: Apply critical patches within 7 days
- **Testing**: Test patches in non-production before deployment
- **Documentation**: Document all patches and changes

## Compliance Audits

### Annual Assessment
- **Self-Assessment**: Annual PCI-DSS self-assessment questionnaire (SAQ)
- **External Audit**: Annual external audit by QSA (Qualified Security Assessor)
- **Attestation**: Submit compliance attestation to payment brands
- **Remediation**: Address any findings from audits

### Compliance Validation
- **Level 1 Merchant**: Required for merchants processing > 6M transactions/year
- **Validation Requirements**: Annual on-site assessment, quarterly network scans
- **Reporting**: Submit compliance reports to payment brands
- **Non-Compliance**: Risk of fines, increased fees, or loss of payment processing

## Code Path Mapping

- `src/payment/encryption/` - Encryption and decryption logic
- `src/payment/tokenization/` - Token creation and management
- `src/payment/vault/` - Secure token vault
- `src/security/compliance/` - Compliance monitoring and reporting
