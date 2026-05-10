# Mortgage Document Package Processor - Mermaid Architecture Diagram

Use this Mermaid diagram in Markdown-compatible tools (GitHub, Notion with Mermaid, Mermaid Live Editor, etc.).

```mermaid
flowchart TD
    A[Input: Mixed Mortgage PDF Package<br/>Up to 2,000 pages] --> B[Split package into single pages]

    B --> C{Page has machine-readable text?}
    C -- Yes --> D[Direct text extraction<br/>PyMuPDF / pdfplumber]
    C -- No --> E[OCR extraction<br/>Tesseract / AWS Textract]

    D --> F[Normalize text + layout metadata]
    E --> F

    F --> G[Rule-based classification<br/>Keywords, regex, form markers]
    G --> H{High confidence?}
    H -- Yes --> I[Assign document type]
    H -- No --> J[Lightweight ML classifier]

    J --> K{High confidence?}
    K -- Yes --> I
    K -- No --> L[LLM fallback for hard/ambiguous pages]

    L --> M{Confident result?}
    M -- Yes --> I
    M -- No --> X[Graceful degradation:<br/>flag page for manual review]

    I --> N[Group related pages<br/>name, account number, dates, similarity]
    N --> O[Version reconciliation<br/>Initial vs Final 1003]
    O --> P[Order pages<br/>page numbers, sequence, date logic]

    P --> Q[Validation engine]
    Q --> Q1[Missing page detection<br/>ex: page 3 of 5 missing]
    Q --> Q2[Duplicate page detection]
    Q --> Q3[Missing signature detection]
    Q --> Q4[Incomplete document checks]

    Q1 --> R[Exception report with reason codes]
    Q2 --> R
    Q3 --> R
    Q4 --> R

    P --> S[Structured output<br/>JSON + grouped document bundles]
    S --> T[Decisioning/underwriting systems]
    R --> U[Human review queue]

    B -. Parallel workers .-> V[Scalability target:<br/>~1,000 packages/day]
    G -. Cost control .-> W[Fast, cheap first-pass routing]
    L -. Minimize API spend .-> Y[LLM used only on low-confidence pages]
```
