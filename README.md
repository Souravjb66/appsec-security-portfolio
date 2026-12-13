
# Application Security Portfolio

A practical application security portfolio documenting hands-on security assessments of my own production application.

My focus is on identifying vulnerabilities, understanding their root causes, evaluating their impact, and implementing or recommending practical security improvements.

## About Me

Application Security and AI Security enthusiast focused on mobile application reverse engineering, API penetration testing, backend security, and AI-powered application security.

- 2 years of backend development experience.
- Experience building backend services using Go, nodejs.
- Practical experience with API development, authentication, databases, and application architecture.
- Hands-on learning in web penetration testing and application security.
- Interested in API security, authentication vulnerabilities, AI application security, and secure backend development.


## Professional Experience

### Founder / Backend Engineer — SmartDietAI
**April 2026 – June 2026**

- Built and shipped the backend for an AI-powered meal-planning and food-analysis product using Go and PostgreSQL, owning
  features from implementation through deployment.
- Developed a Redis-backed notification system using Go worker pools to process meal reminders and user-specific notifications
  asynchronously; decoupled notification logic from the main request path and added retries for failed deliveries.
- Integrated LLM-based image and text analysis for food search, meal assessment, and contextual chat, handling requests through
  a cached and batched pipeline to reduce repeated model calls.
- Implemented family data-sharing workflows with PostgreSQL and email invitations, alongside Razorpay subscription flows and
  webhook processing.
- Deployed and operated the application on Neon PostgreSQL and Oracle Cloud VM infrastructure

### Backend Engineer — PlayGG
**February 2025 – January 2026**

- Developed Go backend services and Firebase Cloud Messaging (FCM) notification workflows supporting system notifications
  and targeted marketing alerts.
- Designed a concurrency-safe booking engine in Go/MySQL to coordinate online reservations with offline walk-in bookings;
  used consistency checks to prevent double-booking under concurrent requests.
- Designed REST APIs for customer and admin workflows, implementing JWT-based authentication, middleware, and token-
  bucket rate limiting to protect backend services from abusive traffic spikes.
- Managed application deployments and backend infrastructure on AWS EC2, RDS, and S3; used Go goroutines and channels
  to process asynchronous batch workloads.

### Backend Engineer — Stanverse Technologies (STAN)
**April 2024 – February 2025**

- Contributed to backend services for a large-scale community platform, using Go, Node.js, MySQL, MongoDB, and Redis.
- Implemented multi-layer Redis caching to reduce repeated database reads and improve backend response efficiency.
- Developed a user-streak calculation system that contributed to a reported 12% improvement in user retention.
- Built an asynchronous mission-unlock system that contributed to a reported 8% increase in daily active users.
- Developed internal testing and live-operations tools that helped teams validate backend functionality and configure live
  events with less manual work.

## Security Testing Approach

I started by reverse engineering my own Android application to understand its internal structure and identify API endpoints used by the mobile client.

I then performed security testing of the discovered APIs and application workflows, focusing on:

- APK reverse engineering and API endpoint discovery.
- HTTP request and response analysis.
- Authentication and OTP workflow testing.
- API input validation and authorization testing.
- Backend behavior and business logic investigation.
- AI chatbot security testing, including direct prompt injection and information disclosure.
- Identifying vulnerabilities, implementing fixes, and documenting remediation.


### Custom API Endpoint Discovery Tool (Go)

After reverse engineering my Android application, I developed a custom tool in Go to extract and collect API endpoints from JavaScript bundle files (`.js`).

The tool helped automate API endpoint discovery and build an endpoint inventory for further security testing.

**What I did:**
- Analyzed JavaScript bundle files extracted from the application.
- Developed a Go-based endpoint extraction tool.
- Automatically collected API endpoint references.
- Used the discovered endpoints as input for manual API security testing.

**Technologies:** Go, JavaScript bundle analysis, API security testing.

## Security Assessments

### 1. Authentication API Security Assessment

**Area:** Backend API / Authentication  
**Focus:** OTP workflow validation and input validation  
**Finding:** OTP requests were accepted for unregistered email addresses and requests with missing required parameters.

What I investigated:
- OTP requests for unregistered users.
- Missing required request parameters.
- Email address and domain validation.
- Authentication workflow validation.

Outcome:
- Identified weaknesses in OTP request validation.
- Implemented backend validation fixes.
- Documented remediation and retesting requirements.

[View Authentication API Assessment](./authentication-api-security/README.md)

### 2. AI Security Assessment

**Area:** AI-powered application  
**Focus:** Direct prompt injection and information disclosure

What I investigated:
- Attempts to override existing AI instructions.
- Attempts to obtain system instructions.
- Attempts to manipulate model behavior.
- Attempts to retrieve model and application-context information.
- Attempts to bypass premium restrictions.

Outcome:
- Observed disclosure of existing AI instructions.
- Observed instruction manipulation through user input.
- Observed disclosure of model identity and additional context fields.
- Tested premium-feature bypass; the attempt did not succeed.

[View AI Security Assessment](./ai-security-assessment/README.md)

## Methodology

My testing approach includes:

- Understanding the application's intended behavior.
- Identifying trust boundaries and attack surfaces.
- Testing input validation and authentication workflows.
- Manipulating requests and user-controlled input.
- Evaluating unexpected application behavior.
- Assessing realistic security impact.
- Recommending fixes and documenting retesting.

[View Testing Methodology](./methodology/testing-approach.md)

## Tools and Technologies

Tools used across my practical security learning and assessments include:

- Burp Suite
- OWASP ZAP
- ffuf
- Nmap
- JADX

AI security testing was performed directly through the application's chatbot interface.

Programming and backend experience:
- Go
- Python
- Js/Ts
- Rust
- REST APIs
- SQL and NoSql databases (PostgreSQL,MySql,MongoDb,Redis)
- Authentication and session workflows (JWT,Oauth)
- AWS (EC2, RDS, S3), Oracle cloud, Docker,K8
- Linux (Kali,ParotOS)

## Important Notes

- The application assessed belongs to me.
- Testing was performed for security assessment and improvement purposes.
- Sensitive production information and user data are intentionally excluded.
- Findings describe observed behavior, not assumed impact.
- A successful exploit is not claimed where testing did not demonstrate one.
- Severity ratings are provisional and should be reassessed with full deployment context.

## Education
Bachelor of Computer Applications (BCA) – Indira Gandhi National Open University (IGNOU)
Introduction to cyber security (Cisco Networking Academy)
## Contact

GitHub: https://github.com/Souravjb66
Email: souravjyoti87@gmail.com 
Linkdin: linkedin.com/in/sourav-jyoti-borah-2a6734235
This repository is a living portfolio. Additional assessments, evidence, remediation details, and security research will be added as the work progresses.
