# Kalite

**English** · [Türkçe](README.tr.md)

**Bring accreditation evidence, calculations and program outcomes into one workspace.**

Kalite supports MÜDEK/FEDEK accreditation preparation by connecting course learning
outcomes, program outcomes, assessment data and continuous-improvement evidence
in an auditable reporting chain. Its underlying Öğretim Eşleştirme application
processes department/program data and produces evidence packages.

| Link | Access |
| --- | --- |
| [Product website and screenshot gallery](https://kalite.mehmetfatihdogan.com.tr/) | Service, features and interfaces with sample data |
| [Live app](https://kalite-app.mehmetfatihdogan.com.tr/) | Authorized institution/operator account required |

![Kalite: program overview, curriculum thresholds and improvement evidence](assets/program.webp)

## Features

- **Outcome mapping:** matrices linking course learning outcomes to program outcomes.
- **Assessment:** question-level student scores, exams and outcome achievement calculations; rubric, design project and seminar results join program outcomes with their own weights; student-level outcome transcripts and course syllabi.
- **Program overview:** curriculum coverage, credit/ECTS thresholds, multi-year trends and reports; MÜDEK, FEDEK and TYYÇ framework matrices.
- **Educational objectives and stakeholders:** program educational objectives (PEA) with PEA–PÇ tables, stakeholder lists, survey results and a review cycle.
- **Continuous improvement:** quality cycles, decisions, actions and linked evidence.
- **Auditable reporting:** PDF/Excel exports and program evidence packages with calculation inputs; course and program report versions are immutable and hash-stamped.
- **Access control:** institution, department and user roles.

![Kalite: program evidence package](assets/kanit-paketi.webp)

Institution, person and student information in screenshots is fictitious demo data.
The live app requires an account; the public gallery can be viewed without one.

## Technology

| Layer | Technology and purpose |
| --- | --- |
| Web interface | React, TypeScript, Vite |
| API | NestJS, REST and OpenAPI |
| Data access | Prisma ORM and migrations |
| Database | PostgreSQL; relational model and calculation records |
| Sessions | Argon2id password verification and HttpOnly session cookies |
| Reporting | PDF and Excel generation |
| Deployment / checks | Docker; unit, PostgreSQL integration and build checks |

## Architecture

```mermaid
flowchart LR
    User[Institution / operator] --> Web[React / TypeScript interface]
    Web --> API[NestJS REST API]
    API --> Access[Session and role checks]
    API --> Calculation[Outcome and assessment calculations]
    API --> ORM[Prisma]
    ORM --> DB[(PostgreSQL)]
    Calculation --> Reports[PDF / Excel / evidence package]
```

Assessment data, outcome relationships and reporting inputs share one relational
model. Calculations are reproducible and reports can be traced back to source
data. The product website runs separately from the application's data and sessions.

## Developer

**Mehmet Fatih Doğan** — requirements/data modeling, web and API development,
outcome calculations, reporting, access control, tests and deployment.

[Portfolio & contact](https://mehmetfatihdogan.com.tr/en/) · [GitHub](https://github.com/fatihdogann)

This repository presents the product and its technical architecture.
Service scope and contact information are available on the product website.
