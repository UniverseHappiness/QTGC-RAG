# QTGC-RAG: Policy-Guided Query-Time Graph Compilation for Efficient and Persistent GraphRAG

Official repository for the paper **"QTGC-RAG: Policy-Guided Query-Time Graph Compilation for Efficient and Persistent GraphRAG"**.

## Overview

QTGC-RAG is a framework that incrementally materializes query-specific subgraphs under explicit online budgets, replacing expensive static full-corpus graph construction. It consists of three core modules:

1. **Multi-Faceted Intent Formalization (MFIF)** — Decomposes queries into reasoning facets during seed selection.
2. **Policy-Guided Graph Compilation** — Iteratively expands query-specific subgraphs under budget constraints with an answerability-aware stopping rule.
3. **Consistency-Aware Persistent Cache** — Amortizes repeated compilation through evidence and graph state reuse.
