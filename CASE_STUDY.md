# Case study: ParsingDoc

Bahasa Indonesia: [CASE_STUDY.id.md](CASE_STUDY.id.md) · Overview: [README.md](README.md)

## The challenge

Land registration programmes, surveyors, notaries and accountants in Indonesia spend hours retyping identity cards,
family cards, invoices and other papers. The work has to be accurate, the data is personal, and customers arrive in
bursts: one office can upload hundreds of pages in an afternoon. A small company has to run this without an operations
team.

## The approach

- Treat processing as a queue, not as a web request. Uploading and extracting are separate steps.
- Combine OCR for reading with a language model for structuring, then check the result with ordinary code.
- Never pretend. An unreadable or empty result is shown as such, and the user is not charged for it.
- Use managed services so that one person can operate the system.
- Write the rules down, so that AI coding agents can help without putting money or personal data at risk.

## Architecture decisions

| Decision | Why | Trade-off |
|---|---|---|
| Queue with a conservative dispatch rate and per-user fairness | Bursts wait instead of overloading the AI service | A very large batch takes longer |
| One retry layer for AI calls | Prevents a failure from multiplying cost | Longer outages still need a user retry |
| Empty output is a failure | Protects trust and the customer's credit | More visible failures during provider contention |
| Gemini first; other AI providers only as fallback behind an approval switch | Personal data goes to no new processor without notice | Less capacity until the paperwork is done |
| Model choice managed from the admin console, keys kept in a managed vault | Change a model without a release | One more thing to validate and audit |
| Releases are manual, one service at a time, with a named version to return to | Small blast radius | Slower than a one-click deploy |
| The Android app sells nothing | Follows app store payment rules | Customers buy credit on the web |
| Platform monitoring only | Near-zero cost for a small product | Less rich than a paid tool |

## Results

- Web app, admin console and Android app on one backend.
- Processing of a one-page identity document usually takes around ten seconds on the server (median of a small sample
  of 21 documents).
- A configured ceiling of about 9,000 single-page documents per hour, computed from settings; real traffic is still
  early, so this has not been proven under sustained production load.
- A bug that could save and charge an empty result was found in an internal audit, fixed before the pilot and covered
  by tests.
- Health checks that read content, 39 alert policies and daily database backups with a "backup did not happen" alarm.
- More than 2,600 backend and 1,200 Android automated tests without paid AI calls.

## What went wrong, and what changed

A web release once broke sign-in for more than a day while every page still loaded. The response was not only a fix: the
build now refuses incomplete configuration, a monitor checks the live sign-in page, and the release checklist ends with
a real sign-in. The same habit (turn each incident into a guard) shaped the alert scripts and the deploy rules.

## What comes next

- Feature development for B2B partners, and a pilot with early users.
- More AI capacity: priority capacity first, then fallback providers after a quality benchmark and a privacy notice
  update.
- Load testing before raising the processing rate.

---

Author: Muhammad Rijal Tammimi, PT. KAUTSAR SOLUSI TRANSFORMASI DIGITAL. All rights reserved.
