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
  <a href="https://github.com/TheComputationalCore/clinic-management-system/actions/workflows/ci.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/TheComputationalCore/clinic-management-system/ci.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=CI%20Pipeline" alt="CI Pipeline" />
  </a>
  <a href="https://github.com/TheComputationalCore/clinic-management-system/actions/workflows/codeql.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/TheComputationalCore/clinic-management-system/codeql.yml?branch=main&style=for-the-badge&logo=github&logoColor=white&label=CodeQL%20Security" alt="CodeQL Security" />
  </a>
  <img src="https://img.shields.io/badge/Java_17-Spring_Boot_3-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Java 17 & Spring Boot 3" />
  <img src="https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker Compose" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-0284C7?style=for-the-badge" alt="MIT License" />
  </a>
</p>

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=16&duration=3200&pause=1000&color=38BDF8&center=true&vCenter=true&width=820&lines=Role-Based+Access+Control+(RBAC)+%C2%B7+Admin%2C+Doctor+%26+Patient+Portals;Transactional+Appointment+Triage+%26+Digital+Prescription+Workflow;Containerized+Spring+Boot+3+%2B+PostgreSQL+via+Docker+Compose;Automated+CI%2FCD+%26+CodeQL+Static+Application+Security+Testing" alt="Animated Feature Ticker" />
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
