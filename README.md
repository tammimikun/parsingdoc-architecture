# ParsingDoc: architecture of an OCR + AI document extraction product

Bahasa Indonesia: [README.id.md](README.id.md) · Story: [CASE_STUDY.md](CASE_STUDY.md) · Diagrams: [diagrams/](diagrams/)

ParsingDoc turns photos and PDFs of Indonesian documents into clean spreadsheet or JSON data. This repository explains
how it is built. **It contains documentation only: no source code.**

Live product: https://www.parsingdoc.com

## Who it is for

- **Village land registration programmes (PTSL)**: many identity and family documents to type into forms.
- **Surveyors** preparing land files.
- **Notaries and accountants** handling identity documents, invoices, receipts and tax invoices.
- **Businesses digitising forms** and paper records.

## The problem and the solution

Retyping documents is slow and error-prone, and the data is sensitive. ParsingDoc lets a user scan or upload a batch,
choose the document type, and download one structured file. Results that need a human look are flagged for review.
Payment is by prepaid credit; a page that fails is not charged, with one deliberate exception for a clearly wrong
document type.

## High-level architecture

```mermaid
flowchart LR
  U["Web app, Android app, admin console"] --> H["Hosting and CDN"]
  H --> API["Cloud Run services: API"]
  API --> Q[["Cloud Tasks queue"]]
  Q --> W["Cloud Run service: task handler"]
  W --> OCR["Vision OCR"]
  W --> AI["AI router: Gemini, with fallback"]
  API --> DB[("Managed Postgres and sign-in (Supabase)")]
  W --> DB
  API --> FS[("Object storage")]
  W --> FS
  API --> PAY["Payment gateway (Midtrans)"]
  W -.-> MON["Logs, alerts, error reporting"]
  API -.-> MON
```

More detail: [system context](diagrams/system-context.md), [document processing](diagrams/document-processing.md),
[AI routing](diagrams/ai-routing.md), [deploy and observability](diagrams/deploy-observability.md).

## Tech stack

| Area | Technology |
|---|---|
| Compute | Google Cloud Run (via Firebase Functions, Node.js) |
| Queueing and schedules | Cloud Tasks, Cloud Scheduler |
| OCR | Google Cloud Vision |
| AI extraction | Gemini on Vertex AI, with a multi-provider fallback router |
| Data and sign-in | Supabase (managed Postgres) |
| Files | Google Cloud Storage |
| Web | React, Vite, TypeScript on Firebase Hosting |
| Android | Expo / React Native, on-device document scanner |
| Payments | Midtrans |
| Operations | Cloud Logging, Cloud Monitoring, Error Reporting |

## Engineering highlights

- **Queue-based processing with fair scheduling.** Work is admitted per user, so one large batch does not block
  everyone else. The configured dispatch rate allows about 9,000 single-page documents per hour; this is a computed
  ceiling, not a sustained load measured in production.
- **Empty-result guard.** An AI answer that is "successful" but empty is treated as a failure: bounded retries, a clear
  message to the user and the credit returned. The underlying bug was found in an internal audit and fixed before the
  pilot.
- **One owner for retries.** Retries to AI providers happen in a single layer, so failures do not multiply calls.
- **Observability at near-zero cost.** Uptime checks that read page and API content, 39 alert policies, error reporting
  and count-only structured logs, all with platform tools.
- **Multi-provider AI router with admin-managed models.** Built and tested. Non-Google providers stay switched off until
  the privacy notice names them; model management from the admin console is being rolled out.
- **Privacy by design.** Only fake data in tests and examples, an explicit approval switch before any additional AI
  processor can receive data, minimal logging, and design with Indonesia's Personal Data Protection (PDP) Law in mind.
- **Money safety.** Credits are reserved, then consumed or released, and payment notifications are verified and
  idempotent.
- **Automated tests.** More than 2,600 offline backend tests and more than 1,200 Android tests, none of which call a
  paid AI service.

## Lessons learned

- **A page that returns "OK" can still be broken.** A web release built without one configuration value stopped sign-in
  for more than a day while every page loaded. Now the build refuses to run without it, a monitor reads the marker on
  the live sign-in page, and every release ends with a real sign-in.
- **A green monitor is not proof.** A Windows shell silently rewrote the address a health check was watching. Read back
  what was stored, and check content, not only status codes.
- **Success is not the same as a result.** Under load, an AI service can answer politely with nothing. Validate output
  before you save it or charge for it.
- **Raise throughput last.** Keeping the queue rate conservative protects quality while provider capacity is shared.
- **Release builds differ from development builds.** Android code shrinking broke the document scanner only in the
  release build.
- **Cleanup policies affect rollback.** Deleting old build images saves storage and can also delete your way back.

## The owner's role

**Muhammad Rijal Tammimi**, founder and product owner at **PT. KAUTSAR SOLUSI TRANSFORMASI DIGITAL**. He defines the
product, makes the architecture and risk decisions, runs releases, and builds with AI coding agents under written rules:
small reviewed changes, tests first, no unattended access to money or personal data.

## Contact

- LinkedIn: https://www.linkedin.com/in/muhammad-rijal-tammimi-a679115b

## Licence

All rights reserved. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
