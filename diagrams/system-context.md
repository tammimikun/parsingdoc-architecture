# System context / Konteks sistem

A simplified view of who talks to what. / Gambaran sederhana: siapa berbicara dengan apa.

```mermaid
flowchart LR
  subgraph Users
    WEB["Web app"]
    AND["Android app"]
    ADM["Admin console"]
  end
  subgraph Cloud["Google Cloud"]
    HOST["Firebase Hosting"]
    API["Cloud Run service: customer API"]
    AAPI["Cloud Run service: admin API"]
    Q[["Cloud Tasks queue"]]
    W["Cloud Run service: task handler"]
    SCH["Scheduled maintenance"]
    FS[("Object storage")]
    MON["Logging and monitoring"]
  end
  OCR["Vision OCR"]
  AI["Gemini on Vertex AI"]
  ALT["Fallback AI providers (off until approved)"]
  DB[("Managed Postgres (Supabase)")]
  PAY["Midtrans"]

  WEB --> HOST
  AND --> HOST
  ADM --> HOST
  HOST --> API
  HOST --> AAPI
  API --> DB
  API --> FS
  API --> Q
  Q --> W
  W --> OCR
  W --> AI
  W -.-> ALT
  W --> DB
  W --> FS
  SCH --> DB
  API --> PAY
  PAY --> API
  AAPI --> DB
  API -.-> MON
  W -.-> MON
```

Exported images: [SVG](system-context.svg) · [PNG](system-context.png)
