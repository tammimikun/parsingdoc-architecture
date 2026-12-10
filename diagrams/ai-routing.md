# AI provider routing / Routing penyedia AI

Gemini is always first. Other providers are a fallback for capacity problems only. / Gemini selalu lebih dulu. Penyedia
lain hanya cadangan untuk masalah kapasitas.

```mermaid
flowchart TD
  P["Extraction request"] --> M["Primary Gemini model (admin-managed)"]
  M --> OK{"Usable answer?"}
  OK -->|yes| R["Validate and return"]
  OK -->|no, after retries| C{"Capacity or timeout problem?"}
  C -->|no| F["Fail with a clear message"]
  C -->|yes| L{"Fallback configured?"}
  L -->|no| F
  L -->|"another Gemini model"| G2["Gemini fallback"]
  L -->|"another vendor"| A{"Privacy approval given?"}
  A -->|no| F
  A -->|yes| X["Other AI provider"]
  G2 --> V{"Same validation"}
  X --> V
  V -->|pass| R
  V -->|fail| F
```

Exported images: [SVG](ai-routing.svg) · [PNG](ai-routing.png)
