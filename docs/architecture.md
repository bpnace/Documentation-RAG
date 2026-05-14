# Architecture Notes

This document describes the public-safe shape of the documentation RAG system.
It deliberately avoids implementation details that would expose private
infrastructure or make the automation directly reusable.

## System Shape

```mermaid
flowchart TB
  source["Documentation Source"] --> collect["Content Collector"]
  collect --> clean["Content Cleaner"]
  clean --> split["Text Splitter"]
  split --> embed["Embedding Model"]
  embed --> store["Knowledge Store"]
  question["User Question"] --> retrieve["Retriever"]
  store --> retrieve
  retrieve --> answer["Answer Agent"]
```

## Boundaries

- Source locations are abstracted.
- Storage schema is not published.
- Prompt text is replaced with behavior-level descriptions.
- Provider configuration is omitted.
- Query examples are generic and do not include real customer or system data.

## Public Interface

The public artifact exposes only these concepts:

- documentation source
- cleaned content
- chunks
- embedding representation
- retrieved context
- answer draft

No concrete field names, identifiers, endpoints, credentials, prompts, or payload
examples are included.
