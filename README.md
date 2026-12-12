# Dental Clinic Management System — V1

A PHP and relational database learning project for managing dental clinic workflows. The project explores requirements engineering, role-based authorization, clinical record integrity, database design and software testing.

**Status:** V1 development snapshot, not certified clinical software and not ready for production patient data. A subsequent redesign is planned; V2 is not represented by this repository.

## Problem and scope

A clinic needs to separate administrative intake, medical and dental histories, appointments, clinical examinations and account administration. The system models staff, doctor and administrator responsibilities and maintains historical records instead of silently overwriting finalized information.

## Technology and architecture

- PHP 8.x with PDO; MariaDB/MySQL-family relational database and InnoDB.
- Server-rendered HTML, CSS and JavaScript.
- Local development target: Apache/XAMPP.
- Application-layer authentication, authorization, validation and workflow rules; database-layer keys, constraints, transactions and relational integrity.
- Audit events and versioned histories are documented design elements.

Conceptual flow: browser → Apache/PHP request handler → authentication and validation → PDO → relational database → response.

This describes responsibilities, not a claim that the current code is a fully layered MVC implementation.

## Functional areas

| Area | V1 scope represented in the source/docs |
| --- | --- |
| Patient administration | Registration, lookup, editing, archiving |
| Histories | Medical and dental history versions and allergies |
| Scheduling | Appointments and change history |
| Clinical workflow | Visits, examination drafts, finalization and corrections |
| Access control | Staff, doctor, administrator and account requests |
| Integrity | Database constraints and audit trail |

See [Database](DATABASE.md), [Permissions and security](PERMISSIONS_AND_SECURITY.md), [Testing](TESTING.md) and [Assumptions and future requirements](ASSUMPTIONS_AND_FUTURE_REQUIREMENTS.md).

## Engineering case study

**Question:** How can administrative and clinical operations share a database without permitting every user to change every record?

The design separates permissions and patient/visit scope, validates requests on the server, and uses versioned records and transactions for integrity. Hiding a UI control alone is not access control. Database constraints are a complementary safeguard, not a substitute for business rules.

Trade-offs: stricter authorization and immutable records increase design and testing effort, but protect historical accuracy. Clinic-specific requirements and role rules must be validated with stakeholders before real deployment.

## Setup status — important

The public repository currently has PHP, SQL, CSS and documentation files at the root, while the scripts refer to directories such as `config/`, `includes/`, `database/`, `scripts/` and `tests/`. Therefore cloning the current root snapshot is **not a verified installation procedure**.

An archived ZIP is also present; its contents have not been reviewed in this documentation update. Do not assume that archive is safe or complete. The next maintenance task is to recover a consistent source tree, exclude secrets and any real records, and verify a fresh installation with fictional data.

The intended setup sequence, after restoring the layout, is to configure Apache/PHP and MariaDB, import the schema, create a restricted application database account, configure local credentials outside version control, run the setup checker, initialize an administrator, and execute the test suite.

## Quality evidence and limitations

[TESTING.md](TESTING.md) records earlier automated checks in a Linux/PHP 8.3/MariaDB 10.11 environment, including a reported 196 passing application checks and a concurrency test. Those are historical reported results, not tests rerun against this current repository. Windows/XAMPP compatibility, repository layout, security and real clinic acceptance still require verification.

Use synthetic data for demos. Never publish patient records, credentials, database dumps containing personal data or confidential clinic documents. The project is not a medical device or a guarantee of regulatory compliance.

## Development roadmap

- Restore and verify a reproducible V1 source layout and installation.
- Confirm requirements and workflow with the clinic stakeholder.
- For V2, explore clearer separation of patient intake and clinical sessions, tooth-chart interaction, examination/treatment history and simplified notes workflows.
- Define acceptance criteria and regression tests before implementation.
- Improve usability and maintainability without introducing unnecessary infrastructure.

## Learning and contribution

This is a student project using AI-assisted implementation and iterative requirements/design work. The goal is to understand and verify the system, not to claim independent mastery of all generated code. Future contributions should record decisions, experiments and evidence.

Related projects: [Wave Wise](https://github.com/thihabhone274-svg/wave-wise) · [EC Manager](https://github.com/thihabhone274-svg/EC_Manager).
