# Hey, I'm Chris Paul 👋

Most AI systems make the same mistake — every request goes to the same model, regardless of complexity or cost.

I built something that fixes that.

---

## What I'm working on

### [ai-gateway](https://github.com/cp50/ai-gateway) — AI Inference Gateway
An LLM routing layer that sits between applications and providers, deciding in real time which model handles each request — based on intent, model health, and cost.

- 14-layer request pipeline: rate limiting → auth → quota → cache → intent detection → routing → failover → tracking
- Embedding-based intent classification with LLM fallback. Health scoring via Welford's algorithm — O(1) memory, no history stored
- Multi-tenant access control, Redis caching, observability dashboard
- 3 external contributors submitted PRs within 48 hours of launch
- Deployed on Koyeb · Redis via Upstash · Inference via Groq · Infrastructure cost: $0

> The idea came from a patent diagram I was analyzing at work. Routing logic from a UEI system became the foundation for intelligent LLM request handling.

**Stack:** `Node.js` `Redis` `Express` `Groq` `Gemini` `Docker`

---

### [Prompt2Visuals](https://github.com/cp50/prompt2visuals) — Math Visualization Engine
Converts math prompts and equations into animations and plots. Built for students and educators.

- Parses functions like `y = sin(x)`, linear equations, 2D/3D expressions
- Real-time rendering pipeline — video or image output on demand
- Graceful fallback for unsupported inputs, domain validation built in

**Stack:** `Python` `FastAPI` `Manim` `Uvicorn`

---

### [Remote Collaboration Tool](https://github.com/cp50/remote-collaboration-tool) — Real-Time Platform
Full-stack collaboration platform with video calling, messaging, AI meeting summarization, and file management.

- WebRTC video calls via PeerJS, real-time chat via Socket.io
- AI transcription and meeting summarization via Google Gemini
- Built end-to-end: APIs, real-time event handling, frontend UI

**Stack:** `Node.js` `Express` `MongoDB` `Socket.io` `PeerJS` `Google Gemini`

---

## Stack

```
Backend      Node.js · Python · Express · FastAPI · REST APIs
Databases    MongoDB · Redis
AI / LLMs    Google Gemini · Groq · LLM Integration · Embeddings
Infra        Docker · Koyeb · Render · Upstash
Auth         JWT · OAuth
Real-time    Socket.io · WebRTC · PeerJS
```

---

## Open source contributions

- **SymPy** — Fixed simplification for hyperbolic functions (`atanh(tanh(x))`) across real number domains
- **tldr-pages** — Improved `kubectl-describe` documentation for Kubernetes developers
- **freeCodeCamp** — Corrected curriculum content in JavaScript learning track

---

## Currently

- Finishing MCA at Lovely Professional University (graduating Aug 2026)
- Looking for **full-time backend or AI engineering roles** at early-stage or mid-size companies
- Open to: Backend Engineer · AI Engineer · Full Stack Engineer · Software Developer
- Available for: Remote · Delhi · Bangalore · Hyderabad · Mumbai

---

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Chris%20Paul-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/https://www.linkedin.com/in/chrispau1/)
[![Email](https://img.shields.io/badge/Email-reach%20out-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:chrispaul68002@gmail.com)

> *If you're building with LLMs or working on backend infrastructure — I'd love to connect.*
