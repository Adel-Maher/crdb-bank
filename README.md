# crdb-bank

**Course:** Distributed Database Systems — Fall 2026
**Institution:** Faculty of Computers and Data Sciences, Alexandria University
**Deadline:** 21 December 2026

## Overview

`crdb-bank` is a banking transfer system built on CockroachDB v23.1, delivered
as a Python CLI application (no UI) backed by a 3–4 node CockroachDB cluster.

The system must demonstrate the core distributed-database requirements of the
course:

- Schema designed for a distributed database
- Automatic retry on serialization failures
- Idempotent sends
- Connection failover
- Load testing with verified utilisation of all nodes
- Continued operation with a node taken down

## Deliverables

- Application schema
- ERD
- GitHub repository (code and documentation)
- PDF report

## Repository Structure

```
.
├── infra/   # CockroachDB cluster            — Section 1
├── db/      # Database schema                — Section 2
├── app/     # Application code               — Sections 3–4
├── tests/   # Load and failure tests         — Section 5
└── docs/    # ERD and final report           — Sections 2, 6
```

Set-up and run instructions are documented by each section in this repository
as the corresponding component is completed.

## Collaboration

- Section assignments are made by the project lead.
- Each member works in a fork of this repository and submits changes to the
  project lead.
- The project lead reviews submissions and either accepts them or requests
  modifications.
- Course submission coordination (team form) is handled by the project lead.

## Work Breakdown

| Section | Title | Issue |
|---|---|---|
| 1 | Infrastructure & Cluster | [#1](../../issues/1) |
| 2 | Schema & ERD | [#2](../../issues/2) |
| 3 | Resilience Layer | [#3](../../issues/3) |
| 4 | Banking Operations & CLI | [#4](../../issues/4) |
| 5 | Load & Node-Failure Testing | [#5](../../issues/5) |
| 6 | Documentation & Final Report | [#6](../../issues/6) |
