# Test Knowledge Base

This directory contains realistic test inputs for evaluating both knowledge retrieval approaches. The content includes actual business knowledge about payment processing, user management, authentication, and security policies.

## Structure

```
test-knowledge-base/
├── hosted/                           # Files for hosted approach
│   ├── knowledge-base.md            # Root index file
│   ├── payment-services.doc.md      # Payment services business unit index
│   ├── user-platform.doc.md        # User platform business unit index
│   ├── payment-services/
│   │   ├── transaction-processing/
│   │   │   ├── architecture.md
│   │   │   ├── refund-policy.md
│   │   │   └── payment-flow.md
│   │   ├── risk-management/
│   │   │   ├── architecture.md
│   │   │   └── fraud-prevention.md
│   │   └── shared/
│   │       └── PCI-compliance.md
│   ├── user-platform/
│   │   ├── authentication/
│   │   │   ├── architecture.md
│   │   │   └── security-standards.md
│   │   └── user-management/
│   │       ├── architecture.md
│   │       └── data-privacy.md
│   └── global/
│       └── security-policy.md
│
└── zip/                              # Zip files for zip approach (same content as hosted)
    ├── payment-services-transaction-processing.zip (4 docs: architecture, payment-flow, refund-policy, PCI-compliance)
    ├── payment-services-risk-management.zip (2 docs: architecture, fraud-prevention)
    ├── user-platform-authentication.zip (2 docs: architecture, security-standards)
    ├── user-platform-user-management.zip (2 docs: architecture, data-privacy)
    └── global-security-policy.zip (1 doc: security-policy)
```

## Upload Instructions

### For Hosted Approach

Upload the entire `hosted/` directory structure to your blob store, maintaining the directory structure. The root file should be accessible at:

```
https://your-blob-store.com/knowledge-base/knowledge-base.md
```

All relative paths in the index files should resolve correctly based on the `base_url` in the frontmatter.

### For Zip Approach

Upload the zip files from the `zip/` directory. They should be accessible at:

```
https://your-blob-store.com/knowledge-base/business-unit-1/domain-1.zip
https://your-blob-store.com/knowledge-base/business-unit-1/domain-2.zip
https://your-blob-store.com/knowledge-base/business-unit-2/domain-1.zip
https://your-blob-store.com/knowledge-base/business-unit-2/domain-2.zip
```

## Testing

### Hosted Approach

```bash
@knowledge-retrieval-hosted "policy" --root https://your-blob-store.com/knowledge-base/knowledge-base.md
```

### Zip Approach

```bash
@knowledge-retrieval-zip --url https://your-blob-store.com/knowledge-base/payment-services-transaction-processing.zip --search "refund"
```

Or with domain name resolution:

```bash
# Set config.yml with base_url
@knowledge-retrieval-zip transaction-processing --business payment-services --search "refund"
```

## Content Overview

### Payment Services Business Unit
- **Transaction Processing**: Architecture, refund policies, payment flows
- **Risk Management**: Fraud detection architecture, fraud prevention policies
- **Shared**: PCI-DSS compliance requirements

### User Platform Business Unit
- **Authentication**: OAuth2/OIDC architecture, security standards, password policies
- **User Management**: User lifecycle architecture, GDPR compliance, data privacy

### Global
- Security Policy (applies to all business units)

## Test Queries

Try these realistic queries to test both approaches:

1. `"refund policy"` - Should match refund-policy.md in transaction-processing
2. `"PCI compliance"` - Should match PCI-compliance.md
3. `"authentication architecture"` - Should match authentication architecture.md
4. `"fraud prevention"` - Should match fraud-prevention.md
5. `"GDPR"` - Should match data-privacy.md
6. `"password policy"` - Should match security-standards.md
7. `"3D Secure"` - Should match payment-flow.md
8. `"OAuth2"` - Should match authentication architecture.md

