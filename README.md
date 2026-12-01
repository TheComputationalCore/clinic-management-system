<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  Clinic Management System (@TheComputationalCore)                           -->
<!--  Full-Stack Role-Based Healthcare Workflow Platform                         -->
<!--  Dual-Theme Vector Architecture (Auto-adapts to Dark & Light Mode)          -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
  <img src="assets/banner-dark.svg" width="100%" alt="Clinic Management System — Full-Stack Role-Based Healthcare Workflow Platform" />
</picture>

<p align="center">
  <a href="[https://github.com/TheComputationalCore/clinic-management-system/actions/workflows/ci.yml](https://github.com/TheComputationalCore/clinic-management-system/actions/workflows/ci.yml)">
    <img src="[https://img.shields.io/github/actions/workflow/status/TheComputationalCore/clinic-management-system/ci.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=CI%20Pipeline](https://img.shields.io/github/actions/workflow/status/TheComputationalCore/clinic-management-system/ci.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=CI%20Pipeline)" alt="CI Pipeline" />
  </a>
  <a href="[https://github.com/TheComputationalCore/clinic-management-system/actions/workflows/codeql.yml](https://github.com/TheComputationalCore/clinic-management-system/actions/workflows/codeql.yml)">
    <img src="[https://img.shields.io/github/actions/workflow/status/TheComputationalCore/clinic-management-system/codeql.yml?branch=main&style=for-the-badge&logo=github&logoColor=white&label=CodeQL%20Security](https://img.shields.io/github/actions/workflow/status/TheComputationalCore/clinic-management-system/codeql.yml?branch=main&style=for-the-badge&logo=github&logoColor=white&label=CodeQL%20Security)" alt="CodeQL Security" />
  </a>
  <img src="[https://img.shields.io/badge/Java_17-Spring_Boot_3-6DB33F?style=for-the-badge&logo=springboot&logoColor=white](https://img.shields.io/badge/Java_17-Spring_Boot_3-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)" alt="Java 17 & Spring Boot 3" />
  <img src="[https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)" alt="PostgreSQL" />
  <img src="[https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)" alt="Docker Compose" />
  <a href="LICENSE">
    <img src="[https://img.shields.io/badge/License-MIT-0284C7?style=for-the-badge](https://img.shields.io/badge/License-MIT-0284C7?style=for-the-badge)" alt="MIT License" />
  </a>
</p>

<p align="center">
  <a href="[https://git.io/typing-svg](https://git.io/typing-svg)">
    <img src="[https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=16&duration=3200&pause=1000&color=38BDF8&center=true&vCenter=true&width=820&lines=Role-Based+Access+Control+(RBAC)+%C2%B7+Admin%2C+Doctor+%26+Patient+Portals;Transactional+Appointment+Triage+%26+Digital+Prescription+Workflow;Containerized+Spring+Boot+3+%2B+PostgreSQL+via+Docker+Compose;Automated+CI%2FCD+%26+CodeQL+Static+Application+Security+Testing](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=16&duration=3200&pause=1000&color=38BDF8&center=true&vCenter=true&width=820&lines=Role-Based+Access+Control+(RBAC)+%C2%B7+Admin%2C+Doctor+%26+Patient+Portals;Transactional+Appointment+Triage+%26+Digital+Prescription+Workflow;Containerized+Spring+Boot+3+%2B+PostgreSQL+via+Docker+Compose;Automated+CI%2FCD+%26+CodeQL+Static+Application+Security+Testing)" alt="Animated Feature Ticker" />
  </a>
</p>

<p align="center">
  <em>Containerized multi-role healthcare workflow platform engineered with <strong>Spring Boot 3, Spring Security 6, PostgreSQL, and automated DevSecOps pipelines</strong>—enforcing strict transactional integrity across patient scheduling, clinical triage, and digital prescriptions.</em>
</p>

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  EXECUTIVE OVERVIEW                                                         -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 📌 Executive Overview

The **Clinic Management System (CMS)** orchestrates end-to-end outpatient clinical operations through a layered monolithic architecture with strict role isolation across **Administrators**, **Physicians**, and **Patients**.

* **Deterministic Clinical Workflow:** Enforces strict state-machine transitions from patient appointment booking through physician triage (`APPROVED` / `REJECTED`) to immutable digital prescription issuance.
* **Defense-in-Depth Security:** Implements Spring Security 6 filter chains, BCrypt adaptive password hashing, CSRF token validation, and continuous static analysis via GitHub CodeQL.
* **Zero-Friction Container Orchestration:** Deploys the Spring Boot runtime and PostgreSQL instance over an isolated bridge network with persistent volume storage via a single `docker compose` command.

> [!NOTE]
> **Architectural Lineage:** Evolved from [`TheComputationalCore/patient-system`](https://github.com/TheComputationalCore/patient-system), re-architected with multi-role RBAC (`ADMIN`, `DOCTOR`, `PATIENT`), administrative governance dashboards, transactional service boundaries, Docker Compose multi-service networking, and automated CI/CodeQL gates.

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  SYSTEM ARCHITECTURE & REQUEST LIFECYCLE                                    -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🏗 System Architecture & Request Lifecycle

<p align="center">
  <img src="architecture_diagram.svg" width="100%" alt="Layered Monolith System Architecture" />
</p>

### Architectural Style: Layered Monolith

```text
Client (Browser) ──▶ Spring Security 6 Filter Chain ──▶ Controller ──▶ @Transactional Service ──▶ JPA Repository ──▶ PostgreSQL
```

| Layer | Package | Engineering Responsibilities |
| :--- | :--- | :--- |
| **Security Layer** | `security/` | Intercepts HTTP requests via Spring Security 6; enforces role-based endpoint authorization, session hygiene, CSRF protection, and BCrypt password verification. |
| **Controller Layer** | `controller/` | Handles HTTP requests, validates form/DTO payloads, delegates business execution to services, and renders role-specific Thymeleaf views. |
| **Service Layer** | `service/` | Encapsulates core clinical business rules, enforces role and state-transition constraints, and manages `@Transactional` boundaries. |
| **Repository Layer** | `repository/` & `model/` | Abstracts PostgreSQL persistence via Spring Data JPA / Hibernate with normalized entity relationships and query management. |

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  CLINICAL WORKFLOW & STATE MACHINE                                          -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🔄 Clinical Appointment & Prescription Lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING : Patient submits booking request
    PENDING --> APPROVED : Doctor reviews & approves slot
    PENDING --> REJECTED : Doctor declines booking
    APPROVED --> COMPLETED : Consultation & Prescription generated
    REJECTED --> [*]
    COMPLETED --> [*]
```

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  SECURITY & RBAC MATRIX                                                     -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🔐 Security & Role-Based Access Control (RBAC) Matrix

| Domain Capability | `ROLE_ADMIN` | `ROLE_DOCTOR` | `ROLE_PATIENT` | Security Enforcement |
| :--- | :---: | :---: | :---: | :--- |
| **System & User Governance** (Manage Doctors & Patients) | ✅ | ❌ | ❌ | Spring Security URL + Role Guards |
| **Appointment Booking & History** | 🔍 System-Wide | 🔍 Assigned | ✅ Create / View | Principal Ownership Validation |
| **Clinical Triage** (Approve / Reject Bookings) | ❌ | ✅ | ❌ | Physician-ID Ownership Check |
| **Digital Prescription Issuance** | ❌ | ✅ | 🔍 Read-Only | Bound to Approved Appointments |
| **Authentication & Session Hygiene** | ✅ | ✅ | ✅ | BCrypt + HTTP Session + CSRF |

### Core Security Design Principles

* **Adaptive Credential Hashing:** Passwords are salted and hashed with `BCryptPasswordEncoder` prior to persistence—zero plaintext storage.
* **Cross-Site Request Forgery (CSRF) Defense:** Active CSRF synchronizer tokens protect all state-mutating `POST` forms across Admin, Doctor, and Patient portals.
* **Automated Static Vulnerability Scanning:** GitHub CodeQL scans every commit and pull request for SQL injection, XSS, and broken access control patterns.

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  ENTITY RELATIONSHIP MODEL                                                  -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🗂 Entity Relationship Model

<p align="center">
  <img src="er_diagram.png" width="88%" alt="PostgreSQL Entity Relationship Diagram" />
</p>

### Core Entities & Cardinality

| Entity | Role in Domain Model | Key Relationships |
| :--- | :--- | :--- |
| **`User`** | Core authentication principal storing credentials, email/username, and granted role authorities. | Maps `1:1` to role-specific profile metadata |
| **`Doctor`** | Represents medical practitioners, clinical specializations, and availability schedules. | `One Doctor ──▶ Many Appointments` |
| **`Patient`** | Represents registered patients, demographic details, and medical booking history. | `One Patient ──▶ Many Appointments` |
| **`Appointment`** | Tracks scheduled consultations, timestamps, clinical notes, and triage status (`PENDING`, `APPROVED`, `REJECTED`). | Bridges `Doctor` and `Patient` (`N:1` each) |
| **`Prescription`** | Captures diagnosis details, prescribed medications, dosage instructions, and issue timestamps. | `One Appointment ──▶ One Prescription` (`1:1`) |

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  INTERFACE & WORKFLOW SHOWCASE (ALL 6 SCREENSHOTS)                          -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🖥 Application Interface & Workflow Showcase

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>🔐 Role-Aware Authentication</strong><br />
      <sub>Spring Security login gateway with CSRF protection</sub><br /><br />
      <img src="screenshots/login-page.png" alt="Login Page" width="100%" />
    </td>
    <td width="50%" align="center" valign="top">
      <strong>📝 Patient Self-Registration</strong><br />
      <sub>Validated onboarding with BCrypt credential hashing</sub><br /><br />
      <img src="screenshots/registration.png" alt="Registration Page" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>🧑‍💼 Administrator Governance Dashboard</strong><br />
      <sub>Manage doctors, manage patients &amp; system-level visibility</sub><br /><br />
      <img src="screenshots/admin-dashboard.png" alt="Admin Dashboard" width="100%" />
    </td>
    <td width="50%" align="center" valign="top">
      <strong>⚕️ Physician Clinical Dashboard</strong><br />
      <sub>Review bookings, approve/reject slots &amp; issue prescriptions</sub><br /><br />
      <img src="screenshots/doctor-dashboard.png" alt="Doctor Dashboard" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>👤 Patient Health Dashboard</strong><br />
      <sub>Track real-time appointment status &amp; access prescriptions</sub><br /><br />
      <img src="screenshots/patient-dashboard.png" alt="Patient Dashboard" width="100%" />
    </td>
    <td width="50%" align="center" valign="top">
      <strong>📅 Appointment Lifecycle &amp; Booking</strong><br />
      <sub>1. Patient books → 2. Doctor triages → 3. Prescription issued</sub><br /><br />
      <img src="screenshots/booking-appointment.png" alt="Appointment Booking Workflow" width="100%" />
    </td>
  </tr>
</table>

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  TECHNOLOGY STACK                                                           -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🛠 Technology Stack

| Layer / Category | Technology |
| :--- | :--- |
| **Language** | Java 17 |
| **Framework** | Spring Boot 3 |
| **Security** | Spring Security 6 (RBAC, BCrypt, CSRF) |
| **ORM & Persistence** | Hibernate / Spring Data JPA |
| **Database** | PostgreSQL |
| **Template Engine** | Thymeleaf |
| **UI Styling** | Bootstrap 5 |
| **Build & Testing** | Apache Maven · JUnit 5 · Mockito |
| **Containerization** | Docker & Docker Compose |
| **CI/CD & DevSecOps** | GitHub Actions (`ci.yml`) · CodeQL (`codeql.yml`) |

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  CONTAINERIZED DEPLOYMENT & CONFIGURATION                                   -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🐳 Containerized Application Stack (Docker Compose)

The entire stack is containerized using **Docker Compose**, orchestrating:
* **Spring Boot Application Container** (`cms-app`)
* **PostgreSQL Database Container** (`cms-db`)
* **Private Isolated Bridge Network** for internal service-to-service communication
* **Persistent Named Volume** ensuring database durability across container restarts

### ▶ Launch Entire Stack

```bash
git clone https://github.com/TheComputationalCore/clinic-management-system.git
cd clinic-management-system
docker compose up --build
```

Once running, access the application at: **`http://localhost:8085`**

### 🛑 Stop & Clean Up Services

```bash
docker compose down        # Stop containers while preserving database volume
docker compose down -v     # Stop containers and wipe persistent database volume
```

### 🔐 Externalized Configuration Strategy

Datasource parameters are injected via environment variables for 12-factor container portability, falling back cleanly to `src/main/resources/application.properties` during local development:

| Environment Variable | Purpose | Local Default Fallback |
| :--- | :--- | :--- |
| `SPRING_DATASOURCE_URL` | PostgreSQL JDBC connection URL | `jdbc:postgresql://localhost:5432/clinic_db` |
| `SPRING_DATASOURCE_USERNAME` | PostgreSQL authentication username | `postgres` |
| `SPRING_DATASOURCE_PASSWORD` | PostgreSQL authentication password | `postgres` |

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  CI/CD & TESTING STRATEGY                                                   -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🔄 Continuous Integration & Testing Strategy

Every push and pull request to `main` triggers automated validation across two GitHub Actions pipelines:

* **Build & Verification (`ci.yml`):** Compiles Java 17 sources with Maven, runs unit test suites, and verifies the multi-stage Docker image build.
* **Static Security Analysis (`codeql.yml`):** Performs deep semantic security scanning across the codebase to flag vulnerabilities automatically.

### 🧪 Run Local Test Suite

```bash
mvn test
```

Test coverage validates:
* **Service-Layer Unit Tests:** Core clinical workflows and role authorization guards.
* **Business Rule Validation:** Appointment state transitions and prescription constraints.
* **Isolated Persistence Mocking:** Repository layer isolation using **JUnit 5** and **Mockito**.

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  PROJECT STRUCTURE                                                          -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 📁 Repository Structure

```text
clinic-management-system/
├── .github/workflows/
│   ├── ci.yml                      # Maven build, unit tests & Docker image verification
│   └── codeql.yml                  # Automated CodeQL static security scanning
├── assets/
│   ├── banner-dark.svg             # Animated dark-mode hero vector banner
│   └── banner-light.svg            # Animated light-mode hero vector banner
├── screenshots/
│   ├── login-page.png              # Authentication view
│   ├── registration.png            # Patient registration view
│   ├── admin-dashboard.png         # Admin governance portal
│   ├── doctor-dashboard.png        # Physician clinical portal
│   ├── patient-dashboard.png       # Patient appointment & prescription portal
│   └── booking-appointment.png     # Appointment scheduling workflow
├── src/
│   ├── main/
│   │   ├── java/com/thecomputationalcore/cms/
│   │   │   ├── config/             # Application & web configuration
│   │   │   ├── controller/         # HTTP endpoints & view routing
│   │   │   ├── service/            # Transactional business logic
│   │   │   ├── repository/         # Spring Data JPA repositories
│   │   │   ├── security/           # Spring Security 6 & RBAC policies
│   │   │   └── model/              # JPA entities & domain enums
│   │   └── resources/
│   │       ├── templates/          # Thymeleaf HTML views
│   │       ├── static/             # CSS, JS & static frontend assets
│   │       └── application.properties
│   └── test/                       # JUnit 5 & Mockito test suites
├── architecture_diagram.svg        # Layered monolith architecture diagram
├── er_diagram.png                  # Entity relationship diagram
├── Dockerfile                      # Application container build specification
├── docker-compose.yml              # Multi-container App + PostgreSQL orchestration
├── pom.xml                         # Maven project descriptor
└── LICENSE                         # MIT License
```

<br />

<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  ENGINEERING ROADMAP                                                        -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

## 🚀 Engineering Roadmap

* [ ] **RESTful API Layer:** Expose versioned `/api/v1/**` JSON endpoints alongside server-rendered Thymeleaf views.
* [ ] **Swagger / OpenAPI 3.1:** Interactive API specification and schema documentation.
* [ ] **Stateless JWT Authentication:** Dual authentication support for decoupled SPA/mobile clients.
* [ ] **Cloud Deployment (AWS / GCP):** Production deployment with managed RDS/Cloud SQL and HTTPS ingress.
* [ ] **Observability & Audit Logging:** Spring Boot Actuator health/metrics endpoints and immutable clinical audit trails.

---

<p align="center">
  <strong>MIT License</strong> © 2025–2026 <a href="[https://github.com/TheComputationalCore](https://github.com/TheComputationalCore)"><strong>Dinesh Chandra (@TheComputationalCore)</strong></a><br />
  <sub>Engineered with clean layered architecture, role-based security, and automated DevSecOps discipline.</sub>
</p>
