
# Application Security Testing Methodology

## 1. Objective

My approach to application security testing is to understand how an application behaves, identify trust boundaries, investigate unexpected behavior, and determine whether that behavior creates a security risk.

I focus on practical testing rather than relying only on automated scanner results.

## 2. Testing Process

### Step 1: Understand the Application

Before testing, understand:
- What the feature is supposed to do.
- Which users can access it.
- What data it processes.
- Which backend services are involved.
- What security restrictions should apply.

### Step 2: Identify the Attack Surface

Identify the components that accept external input or perform sensitive operations.

Examples:
- Authentication endpoints.
- OTP workflows.
- User profile APIs.
- Database-backed operations.
- AI chatbot interfaces.
- Features with role-based or subscription-based restrictions.

### Step 3: Understand Normal Behavior

Establish a baseline before attempting attacks.

Observe:
- Normal requests and responses.
- Required parameters.
- Authentication requirements.
- Expected application behavior.
- Error handling.
- Access restrictions.

### Step 4: Test Trust Boundaries

Investigate whether the application trusts data or decisions that should be validated.

Examples:
- Does the backend trust client-provided user information?
- Can incomplete requests reach business logic?
- Can unregistered users trigger login OTP operations?
- Can user prompts influence trusted AI instructions?
- Are premium restrictions enforced by the backend?

### Step 5: Test Input and Workflow Validation

Test how the application handles:
- Missing parameters.
- Invalid input.
- Unexpected values.
- Repeated requests.
- Unauthorized operations.
- Unexpected workflow sequences.

### Step 6: Analyze Impact

A suspicious response is not automatically a vulnerability.

Determine:
- What information was exposed?
- What action could an attacker perform?
- Does the issue affect confidentiality, integrity, or availability?
- Is the impact demonstrated or only theoretical?
- Are existing security controls limiting exploitation?

### Step 7: Remediation

Identify the root cause and recommend fixes at the correct layer.

Examples:
- Backend input validation.
- Authentication and authorization checks.
- Resource ownership verification.
- Rate limiting.
- Context minimization.
- Strict output validation.
- Least-privilege access.

### Step 8: Retesting

After fixes:
- Repeat the original test.
- Verify the vulnerable behavior is no longer possible.
- Test legitimate functionality.
- Check for regressions.
- Record evidence of the result.

## 3. Tools

Tools used across my practical security work include:

| Tool | Purpose |
|---|---|
| Burp Suite | HTTP request inspection and manipulation |
| OWASP ZAP | Web application security testing |
| ffuf | Endpoint and content discovery |
| Nmap | Network and service discovery |

AI prompt-injection tests in this portfolio were performed directly through the application's chatbot interface.

## 4. Reporting Standards

Each finding should contain:

- Finding ID.
- Title.
- Severity.
- Affected component.
- Description.
- Expected behavior.
- Observed behavior.
- Reproduction approach.
- Security impact.
- Root cause.
- Remediation.
- Retest status.
- Supporting evidence.

## 5. Severity Assessment

Severity should reflect demonstrated impact, exploitability, affected users, and the application's context.

I use qualitative severity labels:
- Critical
- High
- Medium
- Low
- Informational

A severity rating is provisional until the complete impact and deployment context have been evaluated.

## 6. Ethical Testing

- Test only applications I own or have explicit permission to assess.
- Avoid accessing other users' private data.
- Avoid disruptive testing against production systems.
- Do not publish credentials, tokens, OTPs, or personal information.
- Sanitize screenshots and request/response evidence.
- Document negative test results honestly.

## 7. Continuous Improvement

I use each finding to understand not only how a vulnerability occurs, but also why the application's design allowed it.

My long-term focus is on application security, API security, AI application security, and secure backend engineering.
