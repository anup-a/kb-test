---
title: Refund Policy and Processing Rules
scope: domain
domain: transaction-processing
type: policy
authority: high
last_updated: 2026-02-03T10:00:00Z
summary: "Refund eligibility rules, processing timelines, chargeback handling, and fee structures"
keywords: ["refund", "cancellation", "24-hour-window", "chargeback", "dispute", "merchant-fees"]
source_url: https://company.lark.com/docx/refund-policy
---

# Refund Policy and Processing Rules

## Purpose

This document defines the refund eligibility rules, processing timelines, and chargeback handling procedures for all transactions processed through our payment system.

## Refund Eligibility Rules

### Standard Refund Window
- **24-Hour Window**: All transactions are eligible for full refund within 24 hours of purchase
- **Automatic Approval**: Refunds within 24 hours are automatically approved
- **No Questions Asked**: Customer does not need to provide reason for refund

### Extended Refund Window
- **VIP Customers**: Customers with VIP status (Gold tier and above) have 48-hour refund window
- **Subscription Services**: Recurring subscriptions have 7-day refund window for first payment only
- **Digital Products**: Non-consumable digital products have 14-day refund window

### Non-Refundable Items
- **Consumable Digital Products**: Once consumed (e.g., downloaded, streamed), no refunds
- **Custom Orders**: Customized products/services cannot be refunded after production begins
- **Gift Cards**: Gift card purchases are non-refundable per regulatory requirements

## Refund Processing

### Processing Timeline
- **Automated Refunds**: Processed within 2-4 hours during business hours
- **Manual Review**: Refunds outside standard window require manual review (24-48 hours)
- **Gateway Processing**: Actual refund appears in customer account within 5-10 business days

### Refund Fees
- **Standard Refund**: No fee charged to customer
- **Merchant Fee**: Original transaction fee is not refunded (standard industry practice)
- **Chargeback Fee**: $15 chargeback fee applies if customer disputes after refund window

## Chargeback Handling

### Chargeback Prevention
- **Clear Policies**: Display refund policy clearly at checkout
- **Transaction Descriptors**: Use clear merchant descriptors to avoid confusion
- **Customer Support**: Provide 24/7 support to resolve issues before chargeback

### Chargeback Process
1. **Notification**: Receive chargeback notification from payment processor
2. **Investigation**: Review transaction details and customer communication
3. **Response**: Submit evidence within 10 business days
4. **Resolution**: Accept chargeback or dispute with evidence

### Chargeback Evidence
- Transaction receipt and confirmation emails
- Customer communication history
- Product/service delivery confirmation
- Refund policy acknowledgment

## Exceptions and Overrides

### Manager Override
- Managers can approve refunds outside standard window for:
  - Technical issues preventing product use
  - Service outages or system failures
  - Customer service escalations

### Regulatory Requirements
- **EU Consumer Rights**: 14-day cooling-off period for distance sales
- **Regional Variations**: Some regions have mandatory refund windows (e.g., Australia: 7 days)

## Code Path Mapping

- `src/payment/refund/` - Refund processing logic
- `src/payment/chargeback/` - Chargeback handling
- `src/payment/policy/` - Refund policy validation
