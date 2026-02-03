---
title: Risk Management System Architecture
scope: domain
domain: risk-management
type: architecture
authority: high
last_updated: 2026-02-03T10:00:00Z
summary: "Risk management system architecture with fraud detection models, rule engines, and real-time scoring"
keywords: ["fraud-detection", "risk-scoring", "ML-models", "rule-engine", "velocity-checks", "anomaly-detection"]
source_url: https://company.lark.com/docx/risk-architecture
---

# Risk Management System Architecture

## Overview

The risk management system provides real-time fraud detection and risk scoring for all transactions. It combines machine learning models with rule-based engines to identify suspicious activity while minimizing false positives.

## System Components

### Risk Scoring Engine
- **ML Models**: Trained on historical transaction data (XGBoost, neural networks)
- **Feature Engineering**: 200+ features including device fingerprint, behavioral patterns, transaction history
- **Real-time Scoring**: Score calculated in < 50ms per transaction
- **Score Range**: 0-1000 (higher = higher risk)

### Rule Engine
- **Rule Sets**: Configurable rules for different risk scenarios
- **Rule Priority**: Rules evaluated in priority order, first match wins
- **Rule Types**: Velocity checks, amount thresholds, geographic patterns, device patterns
- **Rule Updates**: Rules can be updated without code deployment

### Device Fingerprinting
- **Fingerprint Generation**: Create unique device fingerprint from browser/device attributes
- **Fingerprint Matching**: Match against known fraudster devices
- **Privacy Compliant**: No PII in fingerprints, GDPR compliant
- **Accuracy**: 95%+ accuracy in device identification

## Risk Scoring Flow

```
Transaction Request
    ↓
Device Fingerprinting
    ↓
Feature Extraction (200+ features)
    ↓
ML Model Scoring
    ↓
Rule Engine Evaluation
    ↓
Final Risk Score
    ↓
Action Decision (Approve/Review/Decline)
```

## Risk Levels and Actions

### Low Risk (Score 0-300)
- **Action**: Auto-approve transaction
- **Processing**: Normal flow, no delays
- **Monitoring**: Sampled for model training

### Medium Risk (Score 301-600)
- **Action**: Require additional authentication (3DS, MFA)
- **Processing**: Slight delay for verification
- **Review**: Flagged for manual review if verification fails

### High Risk (Score 601-800)
- **Action**: Require manual review before approval
- **Processing**: Transaction held pending review
- **Timeline**: Reviewed within 2 hours during business hours

### Very High Risk (Score 801-1000)
- **Action**: Auto-decline transaction
- **Processing**: Immediate decline, no customer notification
- **Investigation**: Automatically flagged for fraud team investigation

## ML Models

### Model Types
- **Transaction Model**: Scores individual transactions
- **Account Model**: Scores account-level risk
- **Device Model**: Scores device-level risk
- **Behavioral Model**: Scores behavioral pattern anomalies

### Model Training
- **Training Data**: 12 months of historical transactions
- **Retraining**: Models retrained weekly with latest data
- **A/B Testing**: New models tested against production models
- **Performance**: 85% precision, 90% recall on fraud detection

## Rule Engine Rules

### Velocity Rules
- **Transaction Velocity**: > 10 transactions in 5 minutes → High risk
- **Amount Velocity**: > $5000 in 1 hour → High risk
- **Card Velocity**: Same card used > 5 times in 1 hour → Medium risk

### Geographic Rules
- **Distance Velocity**: Transaction from location > 1000km from last transaction in < 1 hour → High risk
- **Country Risk**: Transactions from high-risk countries → Medium risk
- **VPN Detection**: Transaction from known VPN IP → Medium risk

### Amount Rules
- **Large Amount**: Single transaction > $10,000 → Medium risk
- **Round Numbers**: Exact round amounts (e.g., $1000.00) → Low risk flag
- **Unusual Amounts**: Amounts ending in .99 or .97 → Low risk flag

## Code Path Mapping

- `src/risk/scoring/` - Risk scoring engine
- `src/risk/models/` - ML model inference
- `src/risk/rules/` - Rule engine implementation
- `src/risk/fingerprinting/` - Device fingerprinting
