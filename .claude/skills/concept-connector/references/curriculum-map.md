# Agent Factory Curriculum Map

Complete concept relationship structure for the 46-chapter curriculum.

Source: https://agentfactory.panaversity.org/docs

---

## Part 1: Theory (No Code)

**Focus**: AI fundamentals, understanding before doing

| Chapter | Concepts | Prerequisites |
|---------|----------|---------------|
| 1 | AI Basics, LLMs | None |
| 2 | Agentic AI Concepts | Chapter 1 |
| 3 | AI-Driven vs AI-Native | Chapters 1-2 |
| 4 | Development Paradigms | Chapters 1-3 |

---

## Part 2: Tools

### Claude Code Ecosystem (Chapter 5)

```
Claude Code (Foundation)
│
├── CLAUDE.md
│   └── Project memory, context persistence
│
├── Skills ──────────────────────────┐
│   ├── SKILL.md (core file)        │
│   ├── scripts/ (executable code)  │
│   ├── references/ (docs)          │ A1 CHECKPOINT
│   └── assets/ (templates)         │ Focus Area
│                                    │
├── MCP Servers ◄───────────────────┘
│   └── External connections (DB, APIs, files)
│
├── Subagents
│   └── Delegated specialized tasks
│
├── Hooks
│   └── Automation triggers
│
└── Plugins
    └── Bundled skill packages
```

**Dependency Chain**:
```
Claude Code Basics
      ↓
   Skills (A1)
      ↓
 MCP Servers
      ↓
  Subagents
      ↓
   Plugins
```

### Git & GitHub (Chapter 6-7)

| Concept | Prerequisites | Enables |
|---------|---------------|---------|
| Git Basics | None | Version control |
| GitHub | Git Basics | Collaboration, CI/CD |
| GitHub Actions | GitHub | Automation |

### Bash Basics (Chapter 8)

| Concept | Prerequisites | Enables |
|---------|---------------|---------|
| Terminal Commands | None | System interaction |
| Shell Scripts | Terminal | Automation |

---

## Part 3: Spec-Kit Plus Methodology

**Focus**: Professional development practices

| Concept | Prerequisites | Enables |
|---------|---------------|---------|
| Specifications | Part 1-2 | Clear requirements |
| Kit Selection | Specifications | Tool choices |
| Plus Iteration | Kit Selection | Continuous improvement |

---

## Part 4: TypeScript (Frontend)

| Concept | Prerequisites | Enables |
|---------|---------------|---------|
| TypeScript Basics | Part 1-3 | Type-safe code |
| React Fundamentals | TypeScript | UI components |
| Next.js | React | Full-stack apps |
| Frontend Agents | All above | AI-powered UIs |

---

## Part 5: Python (Backend)

| Concept | Prerequisites | Enables |
|---------|---------------|---------|
| Python Basics | Part 1-3 | Backend development |
| FastAPI | Python | API development |
| Async Python | FastAPI | Concurrent processing |
| Backend Agents | All above | AI-powered APIs |

---

## Part 6: AI-Native Development

### OpenAI Agents SDK

| Concept | Prerequisites | Enables |
|---------|---------------|---------|
| Agent Architecture | Parts 1-5 | Multi-agent systems |
| Tool Integration | Agent Architecture | External capabilities |
| Memory Systems | Tool Integration | Context persistence |

### FastAPI for Agents

| Concept | Prerequisites | Enables |
|---------|---------------|---------|
| Agent Endpoints | FastAPI, Agents | Serving agents |
| Streaming Responses | Agent Endpoints | Real-time output |
| Agent Orchestration | All above | Complex workflows |

### RAG & TDD for Agents

| Concept | Prerequisites | Enables |
|---------|---------------|---------|
| RAG Basics | Agents, Embeddings | Knowledge retrieval |
| Vector Stores | RAG Basics | Efficient search |
| TDD for Agents | All above | Reliable agents |

---

## Part 7: Production Deployment

```
Docker (Containerization)
      ↓
Kubernetes (Orchestration)
      ↓
Dapr (Distributed Apps)
      ↓
Cloud Deployment (Azure/GCP/AWS)
```

| Concept | Prerequisites | Enables |
|---------|---------------|---------|
| Docker | Parts 1-6 | Containerization |
| Kubernetes | Docker | Scaling |
| Dapr | Kubernetes | Microservices |
| Cloud | All above | Production |

---

## A1 Checkpoint Map

**Goal**: Build 3-5 Claude Code Skills

**Required Concepts**:
1. Claude Code Basics (Chapter 5)
2. SKILL.md Structure
3. Frontmatter & Triggers
4. Bundled Resources
5. Skill Testing

**Concept Dependencies for A1**:
```
Part 1 Theory
     ↓
Claude Code Basics
     ↓
CLAUDE.md Understanding
     ↓
SKILL.md Structure ◄── YOU ARE HERE
     ↓
scripts/ references/ assets/
     ↓
Skill Testing & Iteration
     ↓
A1 COMPLETE (3-5 Skills)
```

---

## Mental Model Library

| Concept Pair | Analogy |
|--------------|---------|
| MCP + Skills | Hands + Brain |
| CLAUDE.md + Skills | Memory + Abilities |
| Skills + Subagents | Expertise + Delegation |
| Hooks + Skills | Triggers + Actions |
| Skills + Plugins | Loose files + Packaged bundle |
| Docker + Kubernetes | Container + Fleet manager |
| RAG + Embeddings | Library + Card catalog |

---

## Common Learning Gaps

| If Struggling With | Check These First |
|--------------------|-------------------|
| Skills not triggering | Frontmatter description field |
| MCP not connecting | Claude Code basics, permissions |
| Subagents failing | Skills + MCP fundamentals |
| Deployment issues | Docker basics, container concepts |
| Agent responses poor | RAG setup, prompt engineering |

---

## Cross-Part Connections

| From | To | Connection Type |
|------|-----|-----------------|
| Part 2 Skills | Part 6 Agents | Skills become agent tools |
| Part 4 TypeScript | Part 6 Frontend Agents | UI for agents |
| Part 5 Python | Part 6 Backend Agents | Agent APIs |
| Part 6 Agents | Part 7 Docker | Containerize agents |
| All Parts | A1 Checkpoint | Skills encode learning |
