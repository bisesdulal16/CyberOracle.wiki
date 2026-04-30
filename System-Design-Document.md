# CyberOracle System Design Document

**Project Activity ID:** BDP3  
**Phase:** Plan  
**Tool Category:** Software System Design Tool  
**Activity:** System Design  
**Team Member Responsible:** Bishesh Dulal  
**Project:** CyberOracle Secure AI Gateway

---

## 1. Purpose

The purpose of this document is to define the system design for **CyberOracle**, a Secure AI Gateway that protects AI and Large Language Model interactions through input validation, security scanning, policy enforcement, output filtering, logging, monitoring, and compliance visibility.

This document represents the planning output for project activity **BDP3**. It includes the following system design outputs:

- System architecture
- Functional design
- Data flow diagrams
- Test plan
- Infrastructure configuration plan
- Selected DevSecOps tools

CyberOracle is designed to sit between users, client applications, internal services, and AI model providers. Its main purpose is to inspect AI requests and responses before they are trusted, logged, stored, or returned to the user.

---

## 2. System Overview

CyberOracle is a security gateway for AI applications. It receives user or application requests, validates them, scans them for sensitive data or malicious patterns, applies policy decisions, routes safe requests to AI models or internal services, filters model outputs, and logs security activity for monitoring and compliance review.

The system supports a defense-in-depth approach by combining:

- Input validation
- Authentication and role-based access control
- Data Loss Prevention scanning
- Policy enforcement
- Signature-based threat detection
- Anomaly-based risk scoring
- AI model routing
- Output validation
- Sensitive data removal
- Secure logging
- Metrics collection
- Compliance and security monitoring

---

## 3. System Goals

The major goals of CyberOracle are:

1. **Secure AI requests before they reach the model**  
   CyberOracle checks prompts and API requests for risky content, malformed input, sensitive information, prompt injection attempts, and unauthorized behavior.

2. **Protect sensitive data**  
   The system detects and removes sensitive information such as credentials, tokens, personal data, and other protected content before it is exposed to an AI model or returned to the user.

3. **Enforce security policies**  
   CyberOracle applies policy rules to decide whether a request should be allowed, blocked, sanitized, flagged, or logged.

4. **Monitor AI system activity**  
   Logs, metrics, and dashboards provide visibility into request volume, blocked requests, sensitive data findings, system health, and security events.

5. **Support compliance monitoring**  
   CyberOracle provides evidence for security monitoring, audit logging, and compliance mapping through dashboards, logs, reports, and security findings.

---

## 4. System Architecture

CyberOracle uses a modular architecture centered around a FastAPI-based API gateway. The gateway coordinates authentication, input validation, security scanning, policy decisions, routing, output filtering, logging, and monitoring.

![Figure 1. CyberOracle Internal System Architecture and Component Interaction Diagram](https://github.com/user-attachments/assets/f121ed19-ffc5-49c1-906e-a451d5912c74)

**Figure 1. CyberOracle Internal System Architecture and Component Interaction Diagram.**

### 4.1 Main Components

| Component | Description |
|---|---|
| User / Client Application | Sends AI requests to CyberOracle and receives the final response. |
| CyberOracle API Gateway | Main FastAPI layer that receives requests, validates input, and coordinates internal services. |
| Authentication + RBAC | Confirms user identity and checks role-based permissions before processing requests. |
| Input Validation | Verifies request structure, required fields, data types, and allowed input formats. |
| DLP Engine | Scans requests and responses for sensitive data such as secrets, tokens, private information, or regulated data. |
| Policy Engine | Applies security rules and determines whether requests should be allowed, blocked, sanitized, or flagged. |
| Model Router | Routes approved requests to an external LLM API or internal AI/tool service. |
| Output Filter | Reviews AI or tool responses before returning them to the user. |
| Sensitive Data Removal | Sanitizes responses when sensitive information is detected. |
| Logging Service | Stores request logs, security events, detection results, policy decisions, and audit data. |
| Metrics Service | Generates operational and security metrics for monitoring dashboards. |
| PostgreSQL Logs Database | Stores structured logs, audit records, request metadata, and security findings. |
| Prometheus | Collects application and system metrics. |
| Grafana | Displays dashboards for system activity, compliance monitoring, and security visibility. |
| LLM API / AI Model | External or internal model that processes approved AI requests. |
| Internal Tools / Services | Optional internal tools or services that may process requests instead of an external LLM. |

---

## 5. High-Level Architecture Flow

The high-level architecture follows this request flow:

```text
User / Client Application
        |
        v
CyberOracle API Gateway
        |
        v
Input Validation
        |
        v
DLP Scan
        |
        v
Authentication + RBAC
        |
        v
Policy Engine
        |
        v
Request Router
        |
        +----------------------+
        |                      |
        v                      v
External LLM API       Internal Tools / Services
        |                      |
        +----------+-----------+
                   v
CyberOracle Output Filter
        |
        v
Output Validation
        |
        v
Sensitive Data Removal
        |
        v
Final Response to User
```

At the same time, CyberOracle sends log data and metrics to the logging and monitoring stack:

```text
CyberOracle API Gateway
Security Engines
Policy Engine
Output Filter
        |
        v
PostgreSQL Logs + Prometheus Metrics
        |
        v
Grafana Dashboards
```

![Figure 2. CyberOracle Secure AI Gateway Data-Flow Diagram](https://github.com/user-attachments/assets/45aa3e06-9f57-4dd1-85d1-b23871e43500)

**Figure 2. CyberOracle Secure AI Gateway Data-Flow Diagram.**

This diagram shows the complete request and response flow from the user/client application through the CyberOracle API Gateway, input validation, DLP scan, authentication and RBAC, request routing, LLM/internal service processing, output filtering, sensitive data removal, and final response return. It also shows secure logging and monitoring through PostgreSQL logs, Prometheus, and Grafana dashboards.

---

## 6. Functional Design

CyberOracle is divided into functional modules. Each module has a specific responsibility in the AI request and response lifecycle.

![Figure 3. Secure Request-Processing Flow with Policy Enforcement and Output Filtering](https://github.com/user-attachments/assets/3084cc46-f0a1-4ae8-8205-2a501f620da4)

**Figure 3. Secure Request-Processing Flow with Policy Enforcement and Output Filtering.**

This diagram shows the functional request-processing logic. The request moves from input to analysis, policy evaluation, DLP check, AI model response, sensitive data detection, output filtering, and final output. If policy fails, the request is blocked and logged. If sensitive data is detected in output, the response is sanitized before being returned.

### 6.1 Request Intake

The request intake function receives API requests from users or connected applications. Requests are submitted to the FastAPI gateway through defined endpoints.

**Main responsibilities:**

- Accept incoming user prompts or API payloads
- Validate required request fields
- Assign request IDs for tracking
- Forward valid requests to the security pipeline

**Expected output:**

- Accepted request object
- Request metadata
- Initial log event

---

### 6.2 Input Validation

Input validation checks the structure and format of every incoming request before security analysis begins.

**Main responsibilities:**

- Check required fields
- Validate data types
- Reject malformed requests
- Prevent empty, oversized, or invalid input
- Normalize request structure for downstream processing

**Expected output:**

- Validated request
- Rejected invalid request with error message
- Validation logs

---

### 6.3 Authentication and Role-Based Access Control

Authentication confirms who is making the request. Role-based access control determines whether the user or service has permission to perform the requested action.

**Main responsibilities:**

- Verify user or service identity
- Check user role
- Confirm access permissions
- Block unauthorized requests
- Log authentication and authorization decisions

**Expected output:**

- Authorized request
- Blocked unauthorized request
- Authentication and access-control logs

---

### 6.4 Data Loss Prevention Scan

The DLP engine scans both input and output data for sensitive information.

**Examples of sensitive data:**

- API keys
- Passwords
- Authentication tokens
- Private keys
- Personal information
- Financial data
- Health-related data
- Student or education records
- Confidential system information

**Main responsibilities:**

- Detect sensitive information in prompts
- Detect sensitive information in AI responses
- Mark sensitive findings
- Send findings to the policy engine
- Support redaction or blocking decisions

**Expected output:**

- DLP findings
- Redaction recommendations
- Security event logs

---

### 6.5 Policy Engine

The policy engine decides what action should be taken after validation and security scanning.

| Decision | Meaning |
|---|---|
| Allow | Request is safe and can continue. |
| Block | Request is unsafe and should not continue. |
| Redact | Sensitive data should be removed before continuing. |
| Flag | Request can continue, but it should be logged for review. |
| Review | Request requires manual or administrative review. |

**Main responsibilities:**

- Evaluate security findings
- Apply organization rules
- Apply risk thresholds
- Decide whether to allow, block, redact, or flag
- Log the final policy decision

**Expected output:**

- Policy decision
- Risk score
- Security findings
- Audit event

---

### 6.6 Signature-Based Detection

Signature-based detection identifies known threat patterns using predefined rules.

**Examples of detected patterns:**

- Prompt injection phrases
- Jailbreak attempts
- Attempts to reveal system prompts
- Requests to ignore previous instructions
- Credential leakage
- API key patterns
- Encoded or suspicious payloads
- Known malicious keywords or structures

**Main responsibilities:**

- Match input against known risky patterns
- Identify known AI security attacks
- Assign finding severity
- Send results to the policy engine

**Expected output:**

- Signature match results
- Severity level
- Block or flag recommendation

---

### 6.7 Anomaly-Based Detection

Anomaly-based detection identifies unusual behavior that may not match a known signature but still appears risky.

**Examples of anomaly signals:**

- Very long prompts
- Repeated suspicious requests
- Encoded or obfuscated content
- Abnormal request frequency
- Unusual endpoint usage
- High-risk output behavior
- Suspicious combinations of otherwise normal inputs

**Main responsibilities:**

- Score unusual request behavior
- Detect abnormal usage patterns
- Generate risk scores
- Support policy decisions

**Expected output:**

- Anomaly risk score
- Risk category
- Warning or block recommendation

---

### 6.8 Model Router

The model router sends approved requests to the correct destination.

**Possible destinations:**

- External LLM API
- Internal AI model
- Internal tool or service
- Local model service

**Main responsibilities:**

- Route approved requests
- Select proper model or service
- Pass only sanitized request data
- Return model or tool response to the output filter

**Expected output:**

- Routed request
- Model response
- Tool response

---

### 6.9 Output Filter

The output filter scans AI-generated responses before they are returned to the user.

**Main responsibilities:**

- Validate model output
- Detect sensitive information
- Detect unsafe recommendations
- Remove or sanitize sensitive content
- Prevent leaked system information from returning to the user
- Log output findings

**Expected output:**

- Safe response
- Sanitized response
- Blocked response
- Output security log

---

### 6.10 Logging and Monitoring

CyberOracle records request activity, security findings, policy decisions, metrics, and audit records.

**Main responsibilities:**

- Store request logs
- Store security event logs
- Store policy decision records
- Generate operational metrics
- Send metrics to dashboards
- Support compliance evidence collection

**Expected output:**

- Logs
- Metrics
- Alerts
- Audit records
- Dashboard visualizations

---

## 7. Data Flow Design

CyberOracle uses a controlled data flow that checks both the request and the response.

### 7.1 Request Data Flow

```text
1. User submits request.
2. API Gateway receives request.
3. Input Validation checks request format.
4. Authentication and RBAC confirm access.
5. DLP Engine scans request for sensitive data.
6. Signature Detection checks for known attack patterns.
7. Anomaly Detection assigns risk score.
8. Policy Engine decides allow, block, redact, or flag.
9. Request Router sends safe request to LLM API or internal service.
10. LLM or internal service returns response.
11. Output Filter validates response.
12. Sensitive Data Removal sanitizes response if needed.
13. Final response is returned to the user.
14. Logs and metrics are stored for monitoring and audit.
```

### 7.2 Monitoring and Logging Data Flow

```text
API Gateway
Input Validation
DLP Engine
Policy Engine
Model Router
Output Filter
        |
        v
Logging Service
Metrics Service
        |
        v
PostgreSQL Logs Database
Prometheus Metrics Collection
        |
        v
Grafana Dashboards
        |
        v
Compliance Monitoring and Security Review
```

---

## 8. Test Plan

The test plan verifies that CyberOracle performs the expected security, routing, logging, and monitoring functions.

| Test Area | Test Description | Expected Result |
|---|---|---|
| API Endpoint Test | Send valid requests to FastAPI endpoints. | API returns expected response and status code. |
| Invalid Input Test | Submit missing, malformed, or empty input. | Request is rejected with proper error response. |
| Authentication Test | Submit requests with missing or invalid access information. | Unauthorized request is blocked. |
| RBAC Test | Submit requests using different user roles. | Access is allowed or denied based on role. |
| DLP Input Test | Submit prompts containing sensitive data. | Sensitive data is detected, redacted, flagged, or blocked. |
| Signature Detection Test | Submit known prompt injection or jailbreak examples. | Known threat patterns are detected. |
| Anomaly Detection Test | Submit long, encoded, repeated, or unusual prompts. | Risk score increases and request is flagged if needed. |
| Policy Decision Test | Test allow, block, redact, and flag scenarios. | Correct policy decision is applied. |
| Model Routing Test | Submit approved requests for LLM processing. | Request is routed to correct model or internal service. |
| Output Filter Test | Return AI output containing sensitive information. | Output is sanitized or blocked before user receives it. |
| Logging Test | Process normal and blocked requests. | Logs are stored in the database. |
| Metrics Test | Generate multiple requests. | Prometheus metrics update correctly. |
| Dashboard Test | View Grafana dashboards. | Dashboard displays request activity, alerts, and system health. |
| Compliance Monitoring Test | Review logged security events. | Compliance/security findings are visible for review. |

---

## 9. Infrastructure Configuration Plan

CyberOracle is designed to run in a containerized environment. The infrastructure can be deployed using Docker Compose for local or small-scale deployment and expanded later to Kubernetes or Docker Swarm if scaling is required.

### 9.1 Infrastructure Components

| Component | Purpose |
|---|---|
| FastAPI Application Container | Runs the CyberOracle API Gateway and security pipeline. |
| PostgreSQL Database | Stores structured logs, audit data, events, and request records. |
| Prometheus | Collects system and application metrics. |
| Grafana | Displays dashboards for monitoring and compliance visibility. |
| Loki or Logging Stack | Collects and queries application/security logs. |
| Docker Compose | Defines and starts the required containers. |
| Environment File | Stores configuration values such as database URL, service ports, and API settings. |
| GitHub Repository | Stores version-controlled source code and configuration files. |

### 9.2 Deployment Layout

```text
Host Server or Developer Machine
        |
        v
Docker Compose
        |
        |--- cyberoracle-api
        |--- postgres
        |--- prometheus
        |--- grafana
        |--- loki / logging service
```

### 9.3 Configuration Requirements

CyberOracle requires the following configuration values:

- Application port
- Database connection string
- Database username and password
- Logging configuration
- Metrics endpoint
- LLM API endpoint or internal model endpoint
- Authentication settings
- Policy threshold values
- Environment mode such as development, testing, or production

### 9.4 Infrastructure Security Considerations

The infrastructure should follow these security practices:

- Store secrets in environment variables or secret management tools.
- Avoid hardcoding API keys or passwords in source code.
- Restrict database access to trusted services.
- Use role-based access for administrative functions.
- Enable logging for security-related events.
- Back up database records and configuration files.
- Use HTTPS or secure network controls in production.
- Separate development, testing, and production environments when possible.

---

## 10. Selected DevSecOps Tools

The following tool categories support CyberOracle across the DevSecOps lifecycle.

| Phase | Tool Category | Selected / Example Tools | Purpose |
|---|---|---|---|
| Plan | Software system design tool | Diagrams, GitHub Wiki, Draw.io, documentation tools | Create system architecture, functional design, data flow diagrams, test plan, and infrastructure plan. |
| Develop | Integrated development environment and source code repository | VS Code, GitHub | Develop application code and store version-controlled source code. |
| Build | Dependency checking / Bill of Materials checking tool | Dependabot, Safety, pip-audit | Identify dependency vulnerabilities and package risks. |
| Test | Test tool suite and test coverage tool | Pytest, Coverage.py | Run unit tests and measure code coverage. |
| Deploy | Configuration automation tools | Docker Compose, deployment configuration files | Provision and configure application infrastructure. |
| Operate | Backup management | Database backups, Docker volume backups, system snapshots | Protect system data and support recovery. |
| Monitor | ISCM, Compliance Monitor, Logging | Grafana, Prometheus, Loki, PostgreSQL logs | Monitor compliance, system security, logs, alerts, and operational metrics. |

---

## 11. Security Design

CyberOracle uses layered security controls to reduce the risk of unsafe AI usage.

### 11.1 Input Security

Input security controls protect the system before a request reaches an AI model.

**Controls include:**

- Input validation
- Authentication
- Role-based access control
- DLP scan
- Signature-based threat detection
- Anomaly-based risk scoring
- Policy enforcement

### 11.2 Output Security

Output security controls protect users and systems from unsafe AI-generated responses.

**Controls include:**

- Output validation
- Sensitive data detection
- Sensitive data removal
- Unsafe response blocking
- Security event logging
- Compliance monitoring

### 11.3 Logging and Audit Security

Logging and audit controls provide visibility and accountability.

**Controls include:**

- Request logs
- Security event logs
- Policy decision logs
- Authentication logs
- DLP finding logs
- Output filtering logs
- Compliance evidence records

---

## 12. Compliance and Monitoring Design

CyberOracle supports compliance and security monitoring by collecting logs, metrics, alerts, and findings that can be reviewed through dashboards and reports.

### 12.1 Compliance Monitoring

Compliance monitoring focuses on tracking whether system activity aligns with required security and privacy expectations.

**Examples of monitored evidence:**

- Sensitive data findings
- Blocked requests
- Redacted responses
- Authentication failures
- Unauthorized access attempts
- Policy decision outcomes
- Security alerts
- System availability
- Logging coverage

### 12.2 System Security Monitoring

System security monitoring focuses on identifying risks, vulnerabilities, unusual behavior, and potential policy violations.

**Examples of monitored events:**

- Prompt injection attempts
- Jailbreak attempts
- Secrets in prompts
- Secrets in model output
- Repeated suspicious requests
- High-risk anomaly scores
- Failed access attempts
- Application errors
- Service uptime issues

---

## 13. Expected Outputs for BDP3

The expected output for project activity **BDP3** is a system design document containing:

- System architecture
- Functional design
- Data flow diagrams
- Test plan
- Infrastructure configuration plan
- Selected DevSecOps tools
- Security design
- Compliance and monitoring design

This document can be stored in the CyberOracle GitHub Wiki as the official planning and design output for BDP3.

---

## 14. Final Summary

CyberOracle is designed as a Secure AI Gateway that protects AI interactions through validation, policy enforcement, DLP scanning, threat detection, output filtering, logging, monitoring, and compliance visibility. The system architecture separates responsibilities across API processing, authentication, security scanning, policy decisions, model routing, output filtering, storage, and dashboards.

This design provides a clear foundation for the remaining DevSecOps activities, including development, build security checks, testing, deployment automation, backup operations, and continuous monitoring.
