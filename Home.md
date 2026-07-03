# RAG Showcase

Six modern RAG strategies, compared side by side — each served as an OpenAI-compatible
endpoint on a fully-local [Atlas](https://github.com/thekaveh/atlas) stack, with a
reproducible judge-panel evaluation harness that measures which approach wins on which
kind of question.

## 1. Documentation

The complete documentation is published as a site, generated from the repository so it
stays current:

**https://thekaveh.github.io/rag-showcase/**

| Section | Contents |
|---------|----------|
| [Quick Start](https://thekaveh.github.io/rag-showcase/guide/quickstart.html) | One-command bring-up and driving the comparison in Open WebUI |
| [The Six Approaches](https://thekaveh.github.io/rag-showcase/approaches.html) | vanilla, hybrid, contextual, graph, agentic, and n8n-adaptive |
| [Evaluation and Results](https://thekaveh.github.io/rag-showcase/evaluation-methodology.html) | Judge-panel methodology and measured rankings by dataset complexity |
| [Architecture](https://thekaveh.github.io/rag-showcase/architecture.html) | System topology and interactive diagrams |

## 2. Repository

- Source code and README: <https://github.com/thekaveh/rag-showcase>
- Atlas, the fully-local AI stack it runs on: <https://github.com/thekaveh/atlas>

## 3. About this wiki

The canonical documentation is the documentation site, generated automatically from the
repository's `docs/` directory. This wiki is a concise entry point and does not duplicate
that content, so nothing drifts out of date.
