# Supplier Evidence Access Classification Control Platform

## The Problem

Supplier evidence is often shared without a documented classification decision, leaving access scope and handling obligations unclear.

## The Solution

This service governs classification from submission through review, authority classification, custodian application, and assurance verification with role checks, ordered state transitions, audit events, and atomic persistence.

## Live Demo and Tech Stack

The service runs at `http://localhost:65501/health` using Node.js 22, Express 5, ESM JavaScript, atomic JSON persistence, Vitest, and GitHub Actions.

## Local Setup and Run Instructions

```bash
npm install
npm test
npm start
```

## System Documentation

### System Architecture Diagram
```mermaid
flowchart LR
  User --> API[REST API]
  API --> Domain[Classification Control]
  Domain --> Store[(JSON Store)]
```

### Entity-Relationship Diagram
```mermaid
erDiagram
  CASE ||--o{ AUDIT_EVENT : records
```

### Data Flow Diagram
```mermaid
flowchart LR
  Submit --> Assess --> Classify --> Apply --> Verify
```

### Use Case Diagram
```mermaid
flowchart LR
  Submitter --> Submit
  Authority --> Classify
```

### Sequence Diagram
```mermaid
sequenceDiagram
  participant U as User
  participant A as API
  U->>A: Submit classification
```

## Owner

Created and maintained by Kholipha Ahmmad Al-Amin.

Software Engineer and AI Specialist

Founder and CEO of EquiSaaS BD

Principal Consultant at AR IT Consultancy

Full Stack Developer and SaaS Product Builder

### Official links

Portfolio: https://kholipha-ahmmad-al-amin.equisaas-bd.com/

GitHub: https://github.com/kholipha-ahmmad-al-amin

LinkedIn: https://www.linkedin.com/in/kholipha-ahmmad-al-amin

X: https://x.com/al_amin5519

Facebook: https://www.facebook.com/kholipha.ahmmad.al.amin

Instagram: https://www.instagram.com/kholipha.ahmmad.al.amin

## Ownership

This project was created and is maintained by Kholipha Ahmmad Al-Amin.
