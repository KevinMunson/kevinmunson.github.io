***The Archivist: document ingest with small local models***

[Back to the portfolio](/)

A platform that takes company documents (invoices, lab reports, certificates, agreements,
specification books) and files clean records into the systems of truth. One shared base model
serves many small LoRA adapters, one for each domain. I designed and prototyped it at work.

<img src="images/archivist_flow.svg?raw=true" alt="Diagram: the Curator parses, classifies, extracts, normalizes, and stages a document. A person approves. Then the Archivist files the record with deterministic code."/>

### Rules of the design

1. Keep exact facts in databases. Teach the model fluency only.
2. No AI step writes to a system of truth.
3. Never commit a low-confidence money field or legal field automatically.

### Two roles, split at the human approval gate

| Role | Does | Can write to a system of truth |
|---|---|---|
| Curator | Intake, classify, select the adapter, extract, normalize, look up exact facts, stage for approval | No |
| Archivist | After a person approves: file the record in each system, with lineage | Yes, and it is deterministic code |

### Main decisions

- The fragile part is the parse layer (OCR or a vision model), not the language model.
- Serving: one base model plus adapters through vLLM multi-LoRA.
- A pipeline step selects one adapter. Adapters are not stacked.
- Start with prompts only. Add an adapter for a document type when the volume justifies it.
- Exact facts come from SQL tools through MCP. Prose rules come from vector search.
- The weaker the model, the more explicit the tools. An 8B model failed a lookup with three
  hops. One composite SQL tool fixed it.

### What exists

- A read-only MCP data layer with six tools and text search.
- A retrieval index over the specification text.
- A fluency LoRA for Qwen3-8B, trained on specification text.
- A prototype of the classify stage.
- A lab report extractor prototype with a 99% field precision baseline.
