<div align="center">

# John Tenkorang Anim

*Building reliable infrastructure for AI systems: agent runtimes, data systems, and the services that run them.*

Information Science at Cornell University&ensp;·&ensp;Previously Software Engineering Intern at Microsoft CoreAI

[Portfolio](https://john-anim-porfolio.vercel.app/)&ensp;·&ensp;[LinkedIn](https://linkedin.com/in/john-anim)&ensp;·&ensp;[Email](mailto:ja857@cornell.edu)

</div>

<br>

## About

I build the systems that make AI dependable in production: how agents are recorded, evaluated, constrained, and recovered when they go wrong, and the data infrastructure underneath them. When a system is slow or incorrect, I want to know exactly which stage is responsible, and I want tests that prove the fix.

At Microsoft CoreAI, I designed and shipped a platform that replays AI agents on captured production traces to catch silent regressions before rollout. My focus is agent control planes and durable runtimes, evaluation of nondeterministic systems, and database internals, with a long-term aim of making this class of infrastructure practical for institutions across Africa.

<br>

## Selected Work

### [Agent Backtrack](https://github.com/John-Tenkorang-Anim/agent-backtrack)

*Ctrl+Z for your Postgres database and the AI agents writing to it.*

<p align="center">
  <a href="https://www.youtube.com/watch?v=GMC0ZOi9Cgs"><img src="https://img.youtube.com/vi/GMC0ZOi9Cgs/maxresdefault.jpg" alt="Agent Backtrack demo video" width="600"></a><br>
  <sub><a href="https://www.youtube.com/watch?v=GMC0ZOi9Cgs">Watch the demo</a></sub>
</p>

Records every database change with its actor (a person, an application, or an AI agent session), explains in plain English how any row reached its current state, and selectively undoes a single transaction or an entire agent session. Every undo is previewed, checked for conflicts with later edits, and applied atomically, while guardrails stop agents from running destructive commands in the first place.

- Per-row conflict detection, foreign-key-safe atomic apply, and undoable undos
- Four correctness properties verified with property-based tests, 200 cases each
- Natural-language questions answered with validated, read-only SQL

<sub>Python&ensp;·&ensp;PostgreSQL&ensp;·&ensp;FastAPI&ensp;·&ensp;React&ensp;·&ensp;TypeScript&ensp;·&ensp;Docker&ensp;—&ensp;Open source, MIT</sub>

<br>

### [AccessLayer](https://github.com/John-Tenkorang-Anim/AccessLayer)

*Accessible versions of your documents, for blind and low-vision readers.*

<p align="center">
  <a href="https://accesslayer-one.vercel.app/"><img src="https://github.com/John-Tenkorang-Anim/accesslayer/blob/main/assets/accesslayer.png" alt="AccessLayer home page" width="600"></a><br>
  <sub><a href="https://accesslayer-one.vercel.app/">Visit the live application</a></sub>
</p>

Turns papers, books, homework sheets, and résumés into structured text a screen reader can navigate: headings in order, real tables, equations as MathML, editable and runnable code, and figures with their captions and the words printed inside them. Supports PDF, EPUB, MOBI, FB2, XPS, and plain text, and sends nothing to an AI service unless the reader turns that on.

- Layout pipeline with recursive XY-cut column ordering, equation reconstruction from symbol positions, and OCR for text inside charts
- FastAPI service with a durable, retrying job queue and per-user accounts
- Reader built to WCAG 2.2 AA, with automated accessibility checks and keyboard-only, no-JavaScript reading

<sub>Python&ensp;·&ensp;FastAPI&ensp;·&ensp;Next.js&ensp;·&ensp;TypeScript&ensp;·&ensp;Docker&ensp;—&ensp;Open source</sub>

<br>

### [PharmaBoard](https://github.com/John-Tenkorang-Anim/pharmaboard)

*A trusted communications platform for Ghana's pharmacy profession.*

Used by 500 pharmacy students and professionals across 14 Ghanaian institutions. A published notice's audience is frozen in a single transaction and never silently edited, the guarantee the modular Go backend exists to protect. Includes verified identity, a two-person approval workflow, and RxForum, a set of professional discussion communities.

<sub>Go&ensp;·&ensp;PostgreSQL&ensp;·&ensp;React&ensp;·&ensp;TypeScript&ensp;—&ensp;<a href="https://pharmaboard-web.vercel.app">Live application</a></sub>

<br>

## Other Projects

| | |
|---|---|
| [**MedLens AI**](https://github.com/John-Tenkorang-Anim/medlens-ai) | Pneumonia classifier with Grad-CAM overlays showing the region of each X-ray behind the prediction |
| [**GalamseyWatch**](https://github.com/John-Tenkorang-Anim/GalamseyWatch) | Change detection over Sentinel-2 satellite imagery to flag illegal mining sites in Ghana |
| [**Pulse**](https://github.com/John-Tenkorang-Anim/Pulse) | Distributed health-check daemon where checker nodes vote on liveness through quorum consensus |
| [**CodeDoc Analyst Pro**](https://github.com/John-Tenkorang-Anim/codedoc-analyst-pro) | Code analysis service for documentation, refactoring suggestions, and test scaffolding |

<br>

## Toolkit

**Languages**&emsp;Python, Go, Java, C++, Rust, TypeScript, SQL<br>
**Infrastructure**&emsp;PostgreSQL, FastAPI, Node.js, Docker, Kubernetes, Linux, gRPC, OpenTelemetry<br>
**Cloud, Data & ML**&emsp;Azure, GCP, AWS, Spark, PyTorch, XGBoost, scikit-learn<br>
**Frontend**&emsp;React, Next.js, Tailwind CSS

<br>

<div align="center">
<sub>Open to Software Engineering and Machine Learning Engineering internships&ensp;·&ensp;<a href="mailto:ja857@cornell.edu">ja857@cornell.edu</a></sub>
</div>
