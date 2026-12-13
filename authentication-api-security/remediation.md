
# Authentication API Remediation

## Overview

This document describes the backend improvements made after identifying validation weaknesses in the OTP-based login endpoint.

Affected endpoint:

`POST /api/v1/auth/send-otp`

## 1. Registered User Verification

### Problem

The endpoint accepted OTP requests for email addresses that were not registered in the application.

### Fix

Before initiating the login OTP workflow, the backend checks whether the supplied email belongs to an existing registered user.

The OTP operation proceeds only when the account meets the login workflow's eligibility requirements.

### Security benefit

- Prevents login OTP generation for unregistered accounts.
- Reduces unnecessary OTP delivery operations.
- Enforces account eligibility on the backend.

## 2. Required Parameter Validation

### Problem

Requests with missing required parameters were not consistently rejected.

### Fix

Added backend validation to ensure all mandatory request parameters are present and valid before processing.

Invalid requests should be rejected before OTP generation or delivery is initiated.

### Security benefit

- Prevents incomplete requests from reaching business logic.
- Makes endpoint behavior more predictable.
- Reduces unnecessary processing.

## 3. Email Validation

### Problem

Invalid email domains were accepted.

### Fix

Improved email validation before processing the request.

Validation should distinguish between:
- Invalid email syntax.
- Invalid or nonexistent domains.
- Valid email addresses that may still not have a deliverable mailbox.

The application should not restrict users to a hardcoded list of popular email providers.

Where domain deliverability checks are required, DNS/MX checks can provide an additional signal, but they do not prove mailbox ownership.

### Security benefit

- Rejects malformed email input.
- Reduces avoidable delivery failures.
- Supports legitimate email providers without a fixed allowlist.

## 4. Additional Security Considerations

The endpoint should also maintain the following protections:

- Rate limiting for OTP requests.
- OTP expiration.
- OTP single-use enforcement.
- OTP attempt limits.
- Secure random OTP generation.
- Generic responses where account enumeration is a concern.
- No OTP values or secrets in application logs.

These are security considerations for the overall workflow, not additional vulnerabilities claimed in this assessment.

## 5. Retesting Checklist

Record the actual result of each test before marking it verified.

| Test | Expected result | Status |
|---|---|---|
| Registered email | OTP request follows intended login workflow | Pending retest evidence |
| Unregistered email | Request rejected | Pending retest evidence |
| Missing required parameter | Request rejected | Pending retest evidence |
| Invalid email syntax | Request rejected | Pending retest evidence |
| Invalid domain | Rejected according to implemented validation policy | Pending retest evidence |
| Legitimate non-popular email provider | Not rejected solely because of provider name | Pending retest evidence |
| Repeated OTP requests | Existing rate limiting remains effective | Pending retest evidence |

## Conclusion

The remediation focused on enforcing account eligibility and input validation at the backend rather than trusting client-side validation.

The changes improve the reliability and security of the OTP authentication workflow.
