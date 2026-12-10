# Deploy and observability / Deploy dan observability

Manual, small releases, and monitoring with platform tools. / Rilis kecil dan manual, pemantauan dengan alat bawaan.

```mermaid
flowchart LR
  PR["Reviewed pull request"] --> T["Automated tests"]
  T --> ST["Clean release package and pre-release check"]
  ST --> ONE["Release one service"]
  ONE --> VER["Verify the new version"]
  VER --> MOVE["Move traffic to it by name"]
  MOVE --> BACK["Previous version kept for rollback"]
  T --> WEB["Web release with build guard"]
  WEB --> LOGIN["Real sign-in check"]

  MOVE --> LOGS["Structured logs"]
  LOGS --> MET["Metrics from logs"]
  LOGS --> ERR["Error reporting"]
  UP["Uptime checks that read content"] --> AL["Alert policies"]
  MET --> AL
  AL --> MAIL["Operations e-mail"]
  BK["Daily database backup"] --> LOGS
```

Exported images: [SVG](deploy-observability.svg) · [PNG](deploy-observability.png)
