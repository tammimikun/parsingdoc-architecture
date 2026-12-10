# Document processing / Pemrosesan dokumen

From upload to download. / Dari unggah sampai unduh.

```mermaid
sequenceDiagram
  autonumber
  participant U as User app
  participant A as API
  participant S as Storage
  participant Q as Queue
  participant W as Task handler
  participant O as OCR
  participant G as AI model

  U->>A: ask for an upload link
  U->>S: upload file
  U->>A: start processing
  A->>Q: enqueue one document
  Q->>W: deliver
  W->>W: check limits and reserve credit
  W->>O: read text
  W->>G: structure the fields
  G-->>W: answer
  W->>W: validate (empty is a failure)
  alt usable result
    W->>S: save result file
    W-->>Q: done, credit consumed
  else temporary failure
    W-->>Q: retry later, credit returned
  else final failure
    W-->>Q: stop, clear message, credit returned
  end
  U->>A: check progress
  U->>A: download Excel or JSON
```

Exported images: [SVG](document-processing.svg) · [PNG](document-processing.png)
