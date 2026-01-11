---
name: lesson-summarizer
description: Summarize Agent Factory lessons into structured study materials. Use when starting a new lesson, reviewing content, or planning study sessions.
---

# Lesson Summarizer

Process Agent Factory curriculum lessons and produce structured study materials optimized for limited study blocks.

## Activation

Invoke when user says:
- "Summarize Chapter X, Lesson Y"
- "What's in this lesson?"
- "Give me the summary of..."
- "Break down this lesson for me"

## Required Inputs

Gather before generating summary:

| Input | Format | Required |
|-------|--------|----------|
| Lesson | "Chapter X, Lesson Y" or URL | Yes |
| Time available | 30 min / 1 hour / 2 hours | Yes |
| Previous lessons | "Chapter 1-4 done" | Optional |

If lesson or time is missing, ask for it. Never assume.

## Curriculum Source

Primary source: https://agentfactory.panaversity.org/docs

The curriculum covers:
- 46 chapters on Agentic AI development
- AI-Driven and AI-Native paradigms
- Progression toward A1 Checkpoint (building 3-5 skills)

See `references/curriculum-structure.md` for chapter overview.

## Fetching Lesson Content

1. If URL provided, fetch directly using WebFetch
2. If "Chapter X, Lesson Y" format, construct URL from curriculum structure
3. Extract main content, code examples, and key definitions
4. Identify prerequisites and connections to other lessons

## Time-Based Output Rules

Adjust output depth based on available time:

| Time | Sections to Include |
|------|---------------------|
| 30 min | Key Concepts + Vocabulary only |
| 1 hour | Key Concepts + Vocabulary + 1 Practice Exercise |
| 2+ hours | Full output (all sections) |

## Priority Markers

Apply these markers throughout the summary:

| Marker | Meaning | Usage |
|--------|---------|-------|
| 🔴 | Critical for A1 | Skills, hands-on practice, core patterns |
| 🟡 | Important concept | Key understanding, builds foundation |
| 🟢 | Nice to know | Context, history, optional depth |

## Output Format

### For 30-Minute Sessions

```markdown
## 📖 Lesson Summary: [Chapter X, Lesson Y - Title]

⏱️ **Time Needed:** [estimate] | 📊 **Difficulty:** [Easy/Medium/Hard] | [Priority Marker]

### 🎯 Key Concepts (5 Bullets)
1. [Priority Marker] [Core concept 1]
2. [Priority Marker] [Core concept 2]
3. [Priority Marker] [Core concept 3]
4. [Priority Marker] [Core concept 4]
5. [Priority Marker] [Core concept 5]

### 📚 Vocabulary
| Term | Definition |
|------|------------|
| [Term 1] | [One-line definition] |
| [Term 2] | [One-line definition] |
| [Term 3] | [One-line definition] |

### 💡 One-Liner Takeaway
> [Single most important insight from this lesson]
```

### For 1-Hour Sessions

Add to 30-minute format:

```markdown
### 🔗 Connections
- **Builds on:** [Previous lesson/concept]
- **Leads to:** [Future lesson/concept]
- **Related:** [Parallel concepts]

### 💪 Practice Exercise
1. [Priority Marker] [Hands-on task - specific and actionable]
```

### For 2+ Hour Sessions (Full Output)

Add to 1-hour format:

```markdown
### 💪 Practice Exercises
1. [Priority Marker] [Hands-on task 1]
2. [Priority Marker] [Hands-on task 2]
3. [Priority Marker] [Hands-on task 3]

### 📑 Section Breakdown
| Section | Priority | Time | Notes |
|---------|----------|------|-------|
| [Section 1] | 🔴 Must-read | 15 min | [Key point] |
| [Section 2] | 🟡 Important | 10 min | [Key point] |
| [Section 3] | 🟢 Skip-able | 5 min | [Only if time] |

### 🛠️ A1 Checkpoint Relevance
- **Skill idea:** [Potential skill from this lesson]
- **Pattern to use:** [Reusable pattern identified]
- **Connects to skills:** [How this helps build your 3-5 skills]
```

## Content Rules

### Must Include
- Flag prerequisites if lesson requires prior knowledge
- Highlight hands-on components (skills to build, code to write)
- Mark concepts critical for A1 Checkpoint with 🔴
- Include actual code snippets if lesson contains them

### Section Analysis
Identify and label sections as:
- **Must-read**: Core concepts, cannot skip
- **Important**: Builds understanding, read if time permits
- **Skip-able**: Nice context, can skip without losing comprehension

### Difficulty Assessment

| Difficulty | Criteria |
|------------|----------|
| Easy | No prerequisites, conceptual, < 30 min read |
| Medium | Some prerequisites, mix of theory and practice |
| Hard | Multiple prerequisites, complex implementation, > 1 hour |

## Handling Missing Context

If user hasn't specified previous lessons:
1. Check if lesson has explicit prerequisites
2. If yes, ask: "Have you completed [prerequisite]?"
3. If no prerequisites, proceed with summary

## Connection Mapping

For each lesson, identify:

1. **Builds on**: What prior knowledge is assumed?
2. **Leads to**: What does this enable in later lessons?
3. **Related**: What parallel concepts exist in other chapters?

Use curriculum structure to make accurate connections.

## Validation Before Output

Verify:
- [ ] Time-appropriate sections included (no extra for short sessions)
- [ ] All 5 key concepts are genuinely core (not filler)
- [ ] Vocabulary terms are actually new/technical
- [ ] Practice exercises are specific and actionable
- [ ] Priority markers applied consistently
- [ ] Connections reference actual curriculum lessons
- [ ] One-liner captures THE key insight

## Example: 1-Hour Session

**User**: Summarize Chapter 5, Lesson 6. I have 1 hour.

**Output**:

```markdown
## 📖 Lesson Summary: Chapter 5, Lesson 6 - Creating Your First Skill

⏱️ **Time Needed:** 45 min | 📊 **Difficulty:** Medium | 🔴 Critical for A1

### 🎯 Key Concepts
1. 🔴 Skills are folders with SKILL.md files that extend Claude's capabilities
2. 🔴 YAML frontmatter (name + description) triggers skill activation
3. 🔴 Description field is the PRIMARY trigger mechanism (max 200 chars)
4. 🟡 Skills use imperative voice, written for another Claude instance
5. 🟡 Flat hierarchy: all skills live at .claude/skills/ level

### 📚 Vocabulary
| Term | Definition |
|------|------------|
| SKILL.md | Core file containing skill instructions and metadata |
| Frontmatter | YAML section at file start with name and description |
| Bundled Resources | Optional scripts/, references/, assets/ folders |

### 🔗 Connections
- **Builds on:** Lesson 5 (Claude Code basics, tool usage)
- **Leads to:** Lesson 7 (MCP servers, external integrations)
- **Related:** Anthropic's skill-creator meta-skill pattern

### 💪 Practice Exercise
1. 🔴 Create a simple skill that formats your LinkedIn posts with consistent tone

### 💡 One-Liner Takeaway
> Skills encode YOUR expertise so Claude can use it repeatedly without re-explanation.
```

## Error Handling

- **Lesson not found**: Suggest checking URL or chapter/lesson number
- **Ambiguous lesson reference**: Ask for clarification
- **Content too long for time**: Suggest extending time or splitting sessions
- **No hands-on component**: Note this explicitly, suggest related practice
