
# Authentication API Security Assessment

## Overview

This assessment focuses on the OTP-based authentication workflow of my own production application.

The objective was to evaluate whether the backend correctly validates user identity, request parameters, and email input before initiating an OTP operation.

## Scope

Endpoint:

`POST /api/v1/auth/send-otp`

Component:
- Authentication API
- OTP generation and delivery workflow
- Email validation
- Request parameter validation

Testing was limited to my own application.

## Findings

| ID | Finding | Severity |
|---|---|---|
| AUTH-01 | OTP request accepted for unregistered email addresses | Medium (provisional) |
| AUTH-02 | Missing required parameters were not properly rejected | Low–Medium (provisional) |
| AUTH-03 | Invalid email domains were accepted | Low–Medium (provisional) |

These issues were observed as part of the same OTP request workflow. Their individual severity depends on the application's complete authentication design and demonstrated impact.

## What I Did

1. Examined the OTP request workflow.
2. Tested requests using unregistered email addresses.
3. Tested requests with missing required parameters.
4. Tested invalid email inputs and domains.
5. Compared actual behavior with expected authentication behavior.
6. Identified validation weaknesses.
7. Implemented backend validation improvements.

## Remediation

The backend was updated to:
- Verify that the email belongs to an existing registered user before sending a login OTP.
- Validate all required request parameters.
- Validate email addresses and domains instead of accepting invalid input.

See [Remediation](./remediation.md).

## Detailed Report

[Read the Vulnerability Report](./vulnerability-report.md)

## Evidence

The `evidence/` directory is intended for sanitized request/response examples, screenshots, and retest results.

No production credentials, OTP values, or personal user information should be included.
