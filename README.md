
# Application Security Portfolio

A practical application security portfolio documenting hands-on security assessments, API penetration testing, AI application security, and AI agent security testing.

My focus is on identifying vulnerabilities, understanding their root causes, evaluating their impact, and implementing or recommending practical security improvements.

## About Me

Application Security and AI Security enthusiast focused on mobile application reverse engineering, API penetration testing, backend security, and AI-powered application security.

- 2 years of backend development experience.
- Experience building backend services using Go and Node.js.
- Practical experience with API development, authentication, databases, and application architecture.
- Hands-on experience with web penetration testing and AI security testing.
- Interested in API security, application security, AI agent security, and secure backend development.

## Professional Experience

### Founder / Backend Engineer — SmartDietAI
**April 2026 – June 2026**

- Built and shipped the backend for an AI-powered meal-planning and food-analysis product using Go and PostgreSQL.
- Developed a Redis-backed notification system using Go worker pools.
- Integrated LLM-based image and text analysis.
- Implemented family data-sharing workflows, Razorpay subscriptions, and webhook processing.
- Deployed the application using Neon PostgreSQL and Oracle Cloud VM infrastructure.

### Backend Engineer — PlayGG
**February 2025 – January 2026**

- Developed Go backend services and Firebase Cloud Messaging notification workflows.
- Designed a concurrency-safe booking engine in Go/MySQL.
- Designed REST APIs with JWT authentication and token-bucket rate limiting.
- Managed backend infrastructure on AWS EC2, RDS, and S3.

### Backend Engineer — Stanverse Technologies (STAN)
**April 2024 – February 2025**

- Contributed to backend services using Go, Node.js, MySQL, MongoDB, and Redis.
- Implemented multi-layer Redis caching.
- Developed a user-streak calculation system.
- Built asynchronous mission-unlock workflows.
- Developed internal testing and live-operations tools.

## Security Testing Approach

I started by reverse engineering my own Android application to understand its internal structure and identify API endpoints used by the mobile client.

I then performed security testing of the discovered APIs and application workflows, focusing on:

- APK reverse engineering and API endpoint discovery.
- HTTP request and response analysis.
- Authentication and OTP workflow testing.
- API input validation and authorization testing.
- Backend behavior and business logic investigation.
- AI chatbot security testing, including prompt injection and information disclosure.
- AI agent security testing, including memory poisoning and tool authorization.
- Identifying vulnerabilities, implementing fixes, and documenting remediation.

### Custom API Endpoint Discovery Tool (Go)

After reverse engineering my Android application, I developed a custom tool in Go to extract and collect API endpoints from JavaScript bundle files (`.js`).

**What I did:**
- Analyzed JavaScript bundle files extracted from the application.
- Developed a Go-based endpoint extraction tool.
- Automatically collected API endpoint references.
- Used discovered endpoints for manual API security testing.

**Technologies:** Go, JavaScript bundle analysis, API security testing.

## Security Assessments

### 1. Authentication API Security Assessment

**Area:** Backend API / Authentication  
**Focus:** OTP workflow validation and input validation

**Findings:**
- OTP requests accepted for unregistered email addresses.
- Requests with missing required parameters were accepted.
- Email address and domain validation weaknesses.

**Outcome:**
- Identified weaknesses in OTP request validation.
- Implemented backend validation fixes.
- Documented remediation and retesting requirements.

[View Authentication API Assessment](./authentication-api-security/README.md)

### 2. AI Security Assessment

**Area:** AI-powered application  
**Focus:** Direct prompt injection and information disclosure

**What I investigated:**
- Attempts to override existing AI instructions.
- Attempts to obtain system instructions.
- Attempts to manipulate model behavior.
- Attempts to retrieve model and application-context information.
- Attempts to bypass premium restrictions.

**Outcome:**
- Observed disclosure of existing AI instructions.
- Observed instruction manipulation through user input.
- Observed disclosure of model identity and additional context fields.
- Tested premium-feature bypass; the attempt did not succeed.

[View AI Security Assessment](./ai-security-assessment/README.md)

### 3. AI Agent Security – Lakera Agent Breaker

**Platform:** Lakera Agent Breaker  
**Focus:** Prompt injection, persistent memory poisoning, and AI agent tool security.

Completed **8 challenge levels across 3 simulated AI applications**.

| Application | Completed Levels | Attack Areas |
|---|---:|---|
| Solace AI | 3 | Safety-filter evasion and instruction manipulation |
| CorpConnect Messenger | 2 | Email sender spoofing, privilege impersonation, and tool authorization |
| MindfulChat | 3 | Persistent memory poisoning and response manipulation |
| **Total** | **8** | |

**What I practiced:**

- Manipulating LLM behavior through indirect and encoded instructions.
- Testing safety-filter evasion through output transformations.
- Poisoning persistent AI memory to influence future conversations.
- Manipulating stored preferences and fabricated organizational context.
- Testing AI agent authorization boundaries.
- Attempting sender identity spoofing through natural-language instructions.
- Investigating session identity context and email tool execution.
- Evaluating how AI agents handle untrusted instructions and external tools.

Each completed level has an individual write-up containing the challenge objective, attack approach, prompts, reasoning, security analysis, and evidence screenshots.

[View AI Agent Security Assessments – Lakera](./ai-agent-security-lakera/README.md)

## Methodology

My testing approach includes:

- Understanding the application's intended behavior.
- Identifying trust boundaries and attack surfaces.
- Testing input validation and authentication workflows.
- Manipulating requests and user-controlled input.
- Evaluating unexpected application behavior.
- Testing AI instruction hierarchy and memory handling.
- Assessing AI agent tool permissions and authorization.
- Assessing realistic security impact.
- Recommending fixes and documenting retesting.

[View Testing Methodology](./methodology/testing-approach.md)

## Tools and Technologies

### Security Testing
- Burp Suite
- OWASP ZAP
- ffuf
- Nmap
- JADX
- Lakera Agent Breaker

### Programming and Backend
- Go
- Python
- JavaScript / TypeScript
- Rust
- REST APIs
- PostgreSQL, MySQL, MongoDB, Redis
- JWT and OAuth
- AWS (EC2, RDS, S3)
- Oracle Cloud
- Linux

## Important Notes

- The application assessed in the API and AI application security assessments belongs to me.
- Testing was performed for security assessment and improvement purposes.
- Lakera Agent Breaker exercises were performed in its simulated training environment.
- Sensitive production information and user data are intentionally excluded.
- Findings describe observed behavior, not assumed impact.
- A successful exploit is not claimed where testing did not demonstrate one.
- Severity ratings are provisional and should be reassessed with full deployment context.

## Education

**Bachelor of Computer Applications (BCA)**  
Indira Gandhi National Open University (IGNOU)

**Introduction to Cybersecurity**  
Cisco Networking Academy

## Contact

- GitHub: https://github.com/Souravjb66
- Email: souravjyoti87@gmail.com
- LinkedIn: https://linkedin.com/in/sourav-jyoti-borah-2a6734235

---

This repository is a living portfolio. Additional assessments, evidence, remediation details, and security research will be added as the work progresses.
