<!-- ═══════════════════════════════════════════════════════════════════════════ -->
<!--  Clinic Management System (@TheComputationalCore)                           -->
<!--  Full-Stack Role-Based Healthcare Workflow Platform                         -->
<!-- ═══════════════════════════════════════════════════════════════════════════ -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
  <img src="assets/banner-dark.svg" width="100%" alt="Clinic Management System — Full-Stack Role-Based Healthcare Workflow Platform" />
</picture>

<p align="center">
  <a href="https://github.com/TheComputationalCore/clinic-management-system/actions/workflows/ci.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/TheComputationalCore/clinic-management-system/ci.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=CI%20Pipeline" alt="CI Pipeline" />
  </a>
  <a href="https://github.com/TheComputationalCore/clinic-management-system/actions/workflows/codeql.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/TheComputationalCore/clinic-management-system/codeql.yml?branch=main&style=for-the-badge&logo=github&logoColor=white&label=CodeQL%20Security" alt="CodeQL Security" />
  </a>
  <img src="https://img.shields.io/badge/Java_17-Spring_Boot_3-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot 3" />
  <img src="https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker Compose" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-0284C7?style=for-the-badge" alt="MIT License" />
  </a>
</p>

<p align="center">
  <em>Containerized multi-role clinical workflow platform engineered with <strong>Spring Boot 3, Spring Security 6, PostgreSQL, and automated DevSecOps pipelines</strong>—enforcing strict transactional integrity across patient scheduling, clinical triage, and digital prescriptions.</em>
</p>

<br />

## 📌 Executive Overview

The **Clinic Management System (CMS)** orchestrates end-to-end outpatient clinical operations through a layered monolithic architecture with strict role isolation across **Administrators**, **Physicians**, and **Patients**.

* **Deterministic Workflow Engine:** Enforces state-machine transitions from patient appointment booking through physician triage (`APPROVED` / `REJECTED`) to immutable prescription issuance.
* **Defense-in-Depth Security:** Implements Spring Security 6 filter chains, BCrypt adaptive password hashing, CSRF token validation, and continuous static analysis via GitHub CodeQL.
* **Zero-Friction Container Orchestration:** Deploys the Spring Boot runtime and PostgreSQL instance over an isolated bridge network with persistent volume storage via a single `docker compose` command.

> [!NOTE]
> **Architectural Lineage:** Evolved from [`TheComputationalCore/patient-system`](https://github.com/TheComputationalCore/patient-system), re-architected with multi-tenant RBAC, transactional service boundaries, Docker Compose multi-service networking, and automated CI/CodeQL gates.

<br />

## 🏗 System Architecture & Request Lifecycle

<p align="center">
  <img src="assets/architecture_diagram.svg" width="100%" alt="Layered Monolith System Architecture" />
</p>

### Architectural Layer Responsibilities

| Layer | Package | Engineering Responsibilities |
| :--- | :--- | :--- |
| **Security Filter Chain** | `security/` | Intercepts HTTP requests via Spring Security 6; enforces role-based URL matchers, session fixation protection, CSRF tokens, and BCrypt credential verification. |
| **Presentation / Web** | `controller/` | Binds and validates DTOs/form payloads (`jakarta.validation`), delegates to transactional services, and renders server-side Thymeleaf views. |
| **Domain & Transactions** | `service/` | Encapsulates clinical business rules, state-transition guards, and `@Transactional` boundaries to prevent partial writes during booking or prescribing. |
| **Persistence** | `repository/` & `model/` | Abstracts PostgreSQL queries via Spring Data JPA / Hibernate with normalized foreign-key constraints and lazy-loading control. |

<br />

## 🔄 Clinical Workflow & State Machine

```mermaid
stateDiagram-v2
    [*] --> PENDING : Patient books slot
    PENDING --> APPROVED : Doctor accepts appointment
    PENDING --> REJECTED : Doctor declines / slot conflict
    APPROVED --> COMPLETED : Consultation & Prescription issued
    REJECTED --> [*]
    COMPLETED --> [*]
