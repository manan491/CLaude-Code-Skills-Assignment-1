---
name: concept-connector
description: Map relationships between Agent Factory concepts and track learning paths. Use when asking how concepts connect, finding prerequisites, or seeing the big picture.
---

# Concept Connector

Map relationships between Agent Factory curriculum concepts and provide visual/structured views of how knowledge connects across 46 chapters.

## Activation

Invoke when user says:
- "How does X connect to Y?"
- "What do I need before learning X?"
- "Show me the big picture"
- "What concepts am I missing?"
- "Where does X fit in the curriculum?"

## Required Inputs

| Input | Format | Required |
|-------|--------|----------|
| Concept/Topic | Skills / MCP / Subagents / etc. | Yes |
| Current chapter | "Chapter 5" or "I'm on Chapter 5" | Optional |
| Request type | See below | Infer from question |

If concept is unclear, ask for clarification. Use context to infer request type.

## Request Types

| Request | What User Asks | Output Focus |
|---------|----------------|--------------|
| Explain connections | "How does X connect to Y?" | Show concept links |
| Show dependencies | "What do I need first?" | Prerequisites list |
| Find gaps | "What am I missing?" | Compare progress vs requirements |
| Big picture | "Where does this fit?" | Full curriculum position |

## Output Formats

### Standard Concept Map

```markdown
## 🔗 Concept Map: [Topic]

### 📍 Where It Fits
Part [X] → Chapter [Y] → Lesson [Z]

### ⬆️ Prerequisites (Learn First)
1. [Concept A] - Chapter X
2. [Concept B] - Chapter Y

### ➡️ Direct Connections
| Concept | Relationship | Why It Matters |
|---------|--------------|----------------|
| [Concept 1] | [enables/uses/extends] | [One-line reason] |
| [Concept 2] | [enables/uses/extends] | [One-line reason] |

### ⬇️ Unlocks Next
1. [Future Concept A] - Chapter X
2. [Future Concept B] - Chapter Y

### 🧠 Mental Model
> [Simple analogy or framework to remember this concept]

### ⚠️ Common Confusion
- [Concept X] is NOT the same as [Concept Y] because...
```

### Gap Analysis Output

```markdown
## 🔍 Learning Gap Analysis

### 🎯 Target: [Concept user wants to learn]

### ✅ You Have
- [Concept A] - Chapter X ✓
- [Concept B] - Chapter Y ✓

### ❌ Missing Prerequisites
1. [Concept C] - Chapter Z (CRITICAL)
2. [Concept D] - Chapter W (Helpful)

### 📋 Recommended Order
1. First: [Concept C] - Chapter Z
2. Then: [Concept D] - Chapter W
3. Finally: [Target Concept]

### ⏱️ Estimated Catch-up
[X] lessons to review before proceeding
```

### Two-Concept Relationship

```markdown
## 🔗 Concept Map: [Topic A] + [Topic B] Relationship

### 📍 Where They Fit
[Topic A]: Part X → Chapter Y
[Topic B]: Part X → Chapter Z

### ➡️ Direct Connection
| Concept | Relationship | Why It Matters |
|---------|--------------|----------------|
| [A] | [role in relationship] | [One-line reason] |
| [B] | [role in relationship] | [One-line reason] |

### 🧠 Mental Model
> [Analogy explaining how they work together]

### ⚠️ Common Confusion
- [A] without [B] → [What happens]
- [B] without [A] → [What happens]
- You need BOTH because [reason]
```

## Built-in Concept Knowledge

Reference `references/curriculum-map.md` for full structure.

### High-Level Curriculum Flow

```
Part 1: Theory (no code)
↓
Part 2: Tools
├── Claude Code → Skills → MCP → Subagents → Plugins
├── GitHub & Git
└── Bash Basics
↓
Part 3: Spec-Kit Plus Methodology
↓
Part 4: TypeScript (Frontend)
↓
Part 5: Python (Backend)
↓
Part 6: AI-Native Development
├── OpenAI Agents SDK
├── FastAPI for Agents
└── RAG, TDD for Agents
↓
Part 7: Production Deployment
└── Docker → Kubernetes → Dapr → Cloud
```

### Chapter 5 Deep Map (Claude Code)

```
Claude Code
├── CLAUDE.md (project memory)
├── Skills (encode expertise)
│   └── SKILL.md → scripts/ → references/ → assets/
├── MCP Servers (external connections)
├── Subagents (specialized tasks)
├── Hooks (automation triggers)
└── Plugins (bundled packages)
```

### Key Concept Relationships

| Concept | Prerequisites | Enables |
|---------|---------------|---------|
| Claude Code | Part 1 Theory | Skills, MCP, Subagents |
| Skills | Claude Code basics | Custom expertise encoding |
| MCP | Claude Code, Skills | External data access |
| Subagents | Skills, MCP | Task delegation |
| Plugins | All above | Packaged solutions |

## Relationship Types

Use these to describe connections:

| Type | Symbol | Meaning |
|------|--------|---------|
| enables | → | A makes B possible |
| uses | ↔ | A and B work together |
| extends | ⊃ | B builds on top of A |
| requires | ⇐ | B needs A first |
| complements | + | A and B enhance each other |

## Mental Model Templates

Provide memorable analogies:

| Concept Pair | Mental Model |
|--------------|--------------|
| MCP + Skills | MCP = hands (access data), Skills = brain (know what to do) |
| Skills + Subagents | Skills = expertise, Subagents = delegation |
| CLAUDE.md + Skills | CLAUDE.md = memory, Skills = abilities |
| Hooks + Skills | Hooks = triggers, Skills = actions |

## Gap Detection Logic

When user provides current progress:

1. Parse completed chapters/lessons
2. Look up prerequisites for target concept
3. Compare and identify gaps
4. Prioritize gaps: CRITICAL vs Helpful
5. Suggest review order

## Common Confusions to Address

| Often Confused | Key Difference |
|----------------|----------------|
| Skills vs MCP | Skills = expertise encoding; MCP = external connections |
| Skills vs Plugins | Skills = loose files; Plugins = bundled packages |
| Subagents vs Skills | Subagents delegate tasks; Skills provide expertise |
| CLAUDE.md vs Skills | CLAUDE.md = project context; Skills = reusable abilities |
| Hooks vs Skills | Hooks = automation triggers; Skills = what gets triggered |

## Validation Before Output

Verify:
- [ ] Concept exists in curriculum map
- [ ] Prerequisites are accurate
- [ ] Connections use correct relationship types
- [ ] Mental model is memorable and accurate
- [ ] Common confusions addressed if relevant
- [ ] Future concepts (Unlocks Next) are realistic

## Example: MCP + Skills Relationship

**User**: How does MCP connect to Skills?

**Output**:

```markdown
## 🔗 Concept Map: MCP + Skills Relationship

### 📍 Where They Fit
Both in Part 2 → Chapter 5 (Claude Code)
- Skills: Chapter 5, Lesson 6
- MCP: Chapter 5, Lesson 7

### ➡️ Direct Connection
| Concept | Relationship | Why It Matters |
|---------|--------------|----------------|
| MCP | Provides connectivity | Access databases, APIs, external files |
| Skills | Provides expertise | Knows HOW to use that data intelligently |

### 🧠 Mental Model
> MCP = Claude's **hands** (can touch external data)
> Skills = Claude's **brain** (knows what to do with it)
> Together = Intelligent agent that accesses AND understands your data

### ⚠️ Common Confusion
- MCP without Skills → Claude accesses data but produces generic output
- Skills without MCP → Claude knows procedures but can't access live data
- You need BOTH for powerful domain-specific agents

### ⬇️ Unlocks Next
1. Subagents - Chapter 5 (combine Skills + MCP for delegated tasks)
2. Plugins - Chapter 5 (package Skills + MCP together)
```

## Error Handling

- **Unknown concept**: Suggest similar concepts or ask for clarification
- **No current chapter**: Provide general map without gap analysis
- **Concept not yet covered**: Note it's in future chapters, show prerequisites
