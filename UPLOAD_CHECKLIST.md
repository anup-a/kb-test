# Upload Checklist

## Files Created

### Hosted Approach Files (14 files with realistic business content)

**Root & Index Files:**
- ✅ `hosted/knowledge-base.md` - Root index (START HERE)
- ✅ `hosted/business-unit-1.doc.md` - Business unit 1 index
- ✅ `hosted/business-unit-2.doc.md` - Business unit 2 index

**Business Unit 1 Documents:**
- ✅ `hosted/business-unit-1/domain-1/architecture.md`
- ✅ `hosted/business-unit-1/domain-1/policy.md`
- ✅ `hosted/business-unit-1/domain-1/workflow.md`
- ✅ `hosted/business-unit-1/domain-2/architecture.md`
- ✅ `hosted/business-unit-1/domain-2/policy.md`
- ✅ `hosted/business-unit-1/shared/global-policies.md`

**Business Unit 2 Documents:**
- ✅ `hosted/business-unit-2/domain-1/guidelines.md`
- ✅ `hosted/business-unit-2/domain-1/standards.md`
- ✅ `hosted/business-unit-2/domain-2/guidelines.md`
- ✅ `hosted/business-unit-2/domain-2/standards.md`

**Global Documents:**
- ✅ `hosted/global/security-policy.md`

### Zip Approach Files (5 zip files with realistic business content - same as hosted)

- ✅ `zip/payment-services-transaction-processing.zip` - 4 docs: architecture, payment-flow, refund-policy, PCI-compliance
- ✅ `zip/payment-services-risk-management.zip` - 2 docs: architecture, fraud-prevention
- ✅ `zip/user-platform-authentication.zip` - 2 docs: architecture, security-standards
- ✅ `zip/user-platform-user-management.zip` - 2 docs: architecture, data-privacy
- ✅ `zip/global-security-policy.zip` - 1 doc: security-policy

**Total: 11 knowledge documents (same as hosted approach)**

## Upload Steps

### Step 1: Upload Hosted Files

1. Upload entire `hosted/` directory structure to blob store
2. Maintain exact directory structure
3. Ensure root file is accessible at: `https://your-blob-store.com/knowledge-base/knowledge-base.md`
4. Verify all relative paths resolve correctly

**Directory structure to maintain:**
```
knowledge-base/
├── knowledge-base.md
├── payment-services.doc.md
├── user-platform.doc.md
├── payment-services/
│   ├── transaction-processing/
│   ├── risk-management/
│   └── shared/
├── user-platform/
│   ├── authentication/
│   └── user-management/
└── global/
```

### Step 2: Upload Zip Files

1. Upload all 5 zip files to blob store
2. Recommended paths:
   - `knowledge-base/payment-services-transaction-processing.zip`
   - `knowledge-base/payment-services-risk-management.zip`
   - `knowledge-base/user-platform-authentication.zip`
   - `knowledge-base/user-platform-user-management.zip`
   - `knowledge-base/global-security-policy.zip`

### Step 3: Update URLs in Skills

After uploading, update the URLs in your test commands:

**Hosted:**
```bash
@knowledge-retrieval-hosted "policy" --root https://your-blob-store.com/knowledge-base/knowledge-base.md
```

**Zip:**
```bash
@knowledge-retrieval-zip --url https://your-blob-store.com/knowledge-base/payment-services-transaction-processing.zip --search "refund"
```

## Verification

After upload, verify:

1. ✅ Root index file is accessible via HTTP
2. ✅ All index files can be fetched
3. ✅ All knowledge documents can be fetched
4. ✅ Zip files can be downloaded
5. ✅ Zip files can be extracted successfully

## Test Queries

Use these realistic queries to test both approaches:

1. `"refund policy"` - Should find refund-policy.md
2. `"PCI compliance"` - Should find PCI-compliance.md
3. `"authentication architecture"` - Should find authentication architecture.md
4. `"fraud prevention"` - Should find fraud-prevention.md
5. `"GDPR"` - Should find data-privacy.md
6. `"password policy"` - Should find security-standards.md
7. `"3D Secure"` - Should find payment-flow.md
8. `"OAuth2"` - Should find authentication architecture.md
