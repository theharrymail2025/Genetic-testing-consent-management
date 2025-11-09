## Overview

Comprehensive smart contract for managing genetic testing informed consent, result disclosure preferences, and data sharing permissions with HIPAA and GINA compliance patterns.

## Features Implemented

### Consent Management
- Register consent for genetic tests
- Track test types and requirements
- Validate consent periods
- Link to healthcare providers

### Disclosure Preferences
- Result delivery preferences
- Incidental findings handling
- Family notification options
- Carrier status and predisposition results
- Pharmacogenomic data control

### Data Sharing Permissions
- Granular sharing control
- Research participation consent
- Third-party access management
- Time-bound permissions
- Revocation capabilities

### Counseling Tracking
- Pre-test and post-test counseling
- Session documentation
- Patient understanding verification
- Follow-up requirements

### Privacy & Compliance
- HIPAA-compliant patterns
- GINA compliance support
- Pseudonymized patient IDs
- Complete audit trail
- Revocation tracking

## Contract Structure

**Main Contract:** `genetic-consent-manager.clar` (442 lines)

### Data Maps (8)
- Consents
- Disclosure Preferences
- Sharing Permissions
- Counseling Sessions
- Revocations
- Test Types
- Authorization
- Patient Consents

### Public Functions (10)
1. register-test-type
2. register-consent
3. set-disclosure-preferences
4. grant-sharing-permission
5. record-counseling
6. revoke-consent
7. revoke-sharing-permission
8. update-consent-expiration
9. authorize-provider
10. revoke-provider

### Read-Only Functions (8)
- get-consent, get-disclosure-preferences, get-sharing-permission
- get-counseling-session, get-revocation, get-test-type
- is-authorized, is-consent-valid

## Security & Error Handling

- Authorization required for all operations
- Consent validity checks
- Expiration date validation
- 7 error codes covering all failure scenarios
- Owner-only administrative functions

## Technical Details

- **Language**: Clarity
- **Lines**: 442
- **Data Maps**: 8
- **Public Functions**: 10
- **Read-Only Functions**: 8

Contract passes `clarinet check` with full validation.
