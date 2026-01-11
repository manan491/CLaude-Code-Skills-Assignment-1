# Claude Code Skills - Agent Factory A1 Assignment

This repository contains custom Claude Code skills built for the Agent Factory A1 Checkpoint. These skills optimize my daily Agentic AI learning workflow as a Pakistani student.

## 🎬 Demo Video

<div align="center">
  <a href="https://youtu.be/vlVjm-Qq2VQ">
    <img src="https://img.youtube.com/vi/vlVjm-Qq2VQ/maxresdefault.jpg" alt="Claude Code Skills Demo" width="600"/>
  </a>
  <p><em>Click to watch the demo on YouTube</em></p>
</div>

---

## Skills Overview

| Skill | Purpose | Daily Use |
|-------|---------|-----------|
| **daily-planner** | Generate prayer-aligned study schedules | Every morning to plan study blocks |
| **lesson-summarizer** | Summarize lessons into study materials | Before starting any new chapter |
| **concept-connector** | Map relationships between concepts | When confused about how topics connect |
| **skill-creator** | Generate new Claude Code skills | When automating repeated workflows |

---

## 1. Daily Planner

**Location:** `.claude/skills/daily-planner/`

**Purpose:** Generate personalized study schedules aligned with Islamic prayer times (Fajr, Zuhr, Asr, Maghrib, Isha) for studying Agentic AI curriculum.

### Trigger Phrases
- "Plan my study day"
- "Generate today's schedule"
- "What should I study today?"
- "Create my daily plan"

### Required Inputs
- Wake-up time (e.g., 10:15 AM)
- City (Lahore, Karachi, Islamabad)
- Current lesson (e.g., Chapter 5, Lesson 3)
- Energy level (High / Medium / Low)
- Special commitments (optional)

### Features
- Schedules study blocks around prayer times
- Adjusts content based on energy level
- Protects Friday (8-10 PM) and Sunday (5:30-7:30 PM) class times
- Never schedules during prayer times or Maghrib-Isha bazar time
- Enforces breaks every 2 hours

### Daily Usage Example
```
Me: Plan my study day. Woke at 10:15 AM, Lahore, Chapter 5 Lesson 3, Medium energy.
```

---

## 2. Lesson Summarizer

**Location:** `.claude/skills/lesson-summarizer/`

**Purpose:** Process Agent Factory curriculum lessons and produce structured study materials optimized for limited study blocks.

### Trigger Phrases
- "Summarize Chapter X, Lesson Y"
- "What's in this lesson?"
- "Give me the summary of..."
- "Break down this lesson for me"

### Required Inputs
- Lesson (e.g., "Chapter 5, Lesson 6" or direct URL)
- Time available (30 min / 1 hour / 2 hours)
- Previous lessons completed (optional)

### Features
- Time-based output (shorter summaries for shorter sessions)
- Priority markers: Red (Critical for A1), Yellow (Important), Green (Nice to know)
- Includes vocabulary, key concepts, practice exercises
- Maps connections to other lessons
- Identifies A1 Checkpoint relevance

### Daily Usage Example
```
Me: Summarize Chapter 5, Lesson 6. I have 1 hour.
```

---

## 3. Concept Connector

**Location:** `.claude/skills/concept-connector/`

**Purpose:** Map relationships between Agent Factory curriculum concepts and visualize how knowledge connects across all 46 chapters.

### Trigger Phrases
- "How does X connect to Y?"
- "What do I need before learning X?"
- "Show me the big picture"
- "What concepts am I missing?"
- "Where does X fit in the curriculum?"

### Required Inputs
- Concept/Topic (e.g., Skills, MCP, Subagents)
- Current chapter (optional, for gap analysis)

### Features
- Visual concept maps showing prerequisites and dependencies
- Gap analysis comparing progress vs requirements
- Mental models and analogies for remembering concepts
- Common confusion clarification (e.g., Skills vs MCP)
- Full curriculum position mapping

### Daily Usage Example
```
Me: How does MCP connect to Skills?
Me: What do I need before learning Subagents? I'm on Chapter 5.
```

---

## 4. Skill Creator

**Location:** `.claude/skills/skill-creator/`

**Purpose:** Generate new Claude Code skills by gathering requirements and producing standards-compliant SKILL.md files.

### Trigger Phrases
- "Create a skill for..."
- "Make a new skill that..."
- "Build a skill to..."
- "Generate a skill..."

### Requirements Interview Questions
1. What specific problem does this skill solve?
2. Provide 2-3 concrete use case examples
3. What phrases should activate this skill?
4. What inputs will you provide?
5. What should it produce?
6. Does it need scripts or reference docs?
7. How will you know it worked correctly?
8. What should happen with invalid inputs?

### Features
- Generates complete skill folder structure
- Creates valid YAML frontmatter
- Writes imperative-voice instructions
- Includes supporting files (scripts, references, assets)
- Validates against Claude Code skill standards

### Daily Usage Example
```
Me: Create a skill for generating LinkedIn posts about my Agentic AI learning journey.
```

---

## My Daily Workflow

### Morning Routine
1. **Wake up** and invoke `/daily-planner` to get today's schedule
2. See study blocks aligned with prayer times

### Before Each Study Session
1. Use `/lesson-summarizer` to get a quick summary of the lesson
2. Prioritize sections based on time available

### When Stuck or Confused
1. Use `/concept-connector` to understand how topics relate
2. Identify any gaps in prerequisite knowledge

### Automating Repeated Tasks
1. Identify a task I do repeatedly
2. Use `/skill-creator` to build a new skill
3. Reuse the skill going forward

---

## Folder Structure

```
.claude/skills/
├── daily-planner/
│   ├── SKILL.md
│   └── references/
│       └── prayer-times-api.md
├── lesson-summarizer/
│   ├── SKILL.md
│   └── references/
│       └── curriculum-structure.md
├── concept-connector/
│   ├── SKILL.md
│   └── references/
│       └── curriculum-map.md
└── skill-creator/
    └── SKILL.md
```

---

## A1 Checkpoint Alignment

These skills fulfill the A1 Checkpoint requirement of building **3-5 Claude Code skills** that:
- Replace repeated tasks with automation
- Are focused and reusable (one skill, one job)
- Have measurable success criteria
- Are production-ready and shareable

---

## Getting Started

1. Clone this repository
2. Open in VS Code with Claude Code extension
3. Use trigger phrases to invoke any skill
4. Customize skills for your own workflow

---
