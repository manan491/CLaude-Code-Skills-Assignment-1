---
name: daily-planner
description: Generate prayer-aligned daily study schedules for Agentic AI learning. Use when planning study blocks, starting a new day, or adjusting for energy levels.
---

# Daily Planner

Generate personalized daily study schedules aligned with Islamic prayer times for a Pakistani student studying Agentic AI from Agent Factory.

## Activation

Invoke when user says:
- "Plan my study day"
- "Generate today's schedule"
- "What should I study today?"
- "Create my daily plan"

## Required Inputs

Gather these before generating any schedule:

| Input | Format | Example |
|-------|--------|---------|
| Wake-up time | HH:MM AM/PM | 10:15 AM |
| City | Pakistani city name | Lahore |
| Current lesson | Chapter X, Lesson Y | Chapter 5, Lesson 3 |
| Energy level | High / Medium / Low | Medium |
| Special commitments | Time + description | Guest at 4 PM |

If any input is missing, ask for it. Never assume.

## Prayer Times

Fetch prayer times for the given city and date. Reference: https://aladhan.com/prayer-times-api

For common cities (approximate, verify daily):

| City | Fajr | Zuhr | Asr | Maghrib | Isha |
|------|------|------|-----|---------|------|
| Lahore | 5:30 | 12:30 | 3:30 | 5:45 | 7:00 |
| Karachi | 5:45 | 12:40 | 3:45 | 6:00 | 7:15 |
| Islamabad | 5:25 | 12:25 | 3:25 | 5:40 | 6:55 |

Adjust times based on actual prayer time data for the specific date.

## Study Blocks

### Block Definitions

| Block | Timing | Duration | Best For |
|-------|--------|----------|----------|
| Post-Fajr | After Fajr prayer | 1-2 hrs | Complex concepts, deep reading |
| Post-Zuhr | 15 min after Zuhr | 2 hrs | Main lesson progression |
| Post-Asr | 15 min after Asr | 1 hr | Review, light reading |
| Post-Isha | 30 min after Isha | 2-3 hrs | Hands-on practice, skill building |

### Block Availability

Determine available blocks based on wake-up time:

- **Woke before Fajr**: All 4 blocks available
- **Woke after Fajr but before Zuhr**: Post-Zuhr, Post-Asr, Post-Isha
- **Woke after Zuhr**: Post-Asr, Post-Isha only

## Energy-Based Assignment

| Energy | Assignment Rules |
|--------|------------------|
| High | New chapters, complex topics, challenging exercises |
| Medium | Continue current lesson, moderate difficulty |
| Low | Review only, no new concepts, light reading |

## Day-Specific Rules

### Friday
- Reserve 7:00-8:00 PM for class preparation
- Class: 8:00-10:00 PM PKT (fixed)
- Reduce Post-Isha block accordingly

### Sunday
- Reserve 4:30-5:30 PM for class preparation
- Class: 5:30-7:30 PM PKT (fixed)
- Skip or shorten Post-Asr block

## Protected Times (Never Schedule Study)

- During any prayer time (15 min window)
- Bazar/household tasks: Maghrib to Isha
- During class times (Friday/Sunday)
- More than 2 hours continuous without 15-min break

## Output Format

Generate schedule in this exact structure:

```markdown
## 📅 Daily Study Plan - [Day, Date]

🌙 Wake: [time] | 📍 [city] | ⚡ [energy]

### 🕌 Prayer Times
Fajr: [time] | Zuhr: [time] | Asr: [time] | Maghrib: [time] | Isha: [time]

### 📚 Study Blocks

**[Block Name]** ([start]-[end]) → [Chapter/Lesson] | [Activity Type]
**[Block Name]** ([start]-[end]) → [Chapter/Lesson] | [Activity Type]
**[Block Name]** ([start]-[end]) → [Chapter/Lesson] | [Activity Type]

### ⏸️ Breaks
- [time]: 15-min break
- [time]: Bazar/household time

### 🎯 Today's Goal
> [One specific, measurable outcome for the day]

### 📝 Notes
- [Any adjustments for special commitments]
- [Energy-based modifications]
```

## Activity Types

Match activity to block and energy:

| Activity | Best Block | Energy Needed |
|----------|------------|---------------|
| Reading new chapter | Post-Fajr, Post-Zuhr | High |
| Hands-on coding | Post-Isha | High/Medium |
| Video lessons | Post-Zuhr, Post-Asr | Medium |
| Review notes | Post-Asr | Low |
| Practice exercises | Post-Isha | Medium |
| Skill building (A1) | Post-Isha | High/Medium |

## Curriculum Reference

Student is working through Agent Factory: https://agentfactory.panaversity.org/docs

Current focus: A1 Checkpoint - Building 3-5 Claude Code skills

Progression:
1. Read documentation/lesson
2. Watch related videos (if any)
3. Hands-on practice
4. Build skill as output

## Handling Special Commitments

When user mentions commitments:
1. Identify time block affected
2. Shorten or skip that study block
3. Redistribute content to other blocks if possible
4. Note adjustment in schedule

Example: "Guest at 4 PM" → Skip/shorten Post-Asr, add note

## Validation Before Output

Verify:
- [ ] No study during prayer times
- [ ] No study during bazar time (Maghrib-Isha)
- [ ] No block exceeds 2 hrs without break
- [ ] Friday/Sunday class times protected
- [ ] Energy level matches assigned topics
- [ ] All inputs were provided (not assumed)
- [ ] Total study time is realistic

## Example Interaction

**User**: Plan my study day. Woke at 10:15 AM, Lahore, Chapter 5 Lesson 3, Medium energy, no special commitments.

**Output**:

```markdown
## 📅 Daily Study Plan - Saturday, January 11

🌙 Wake: 10:15 AM | 📍 Lahore | ⚡ Medium

### 🕌 Prayer Times
Fajr: 5:32 AM | Zuhr: 12:28 PM | Asr: 3:34 PM | Maghrib: 5:42 PM | Isha: 7:05 PM

### 📚 Study Blocks

**Post-Zuhr** (12:45-2:45 PM) → Chapter 5, Lesson 3 | Continue reading + video
**Post-Asr** (3:50-4:50 PM) → Chapter 5, Lesson 3 | Review notes, summarize key points
**Post-Isha** (7:35-9:35 PM) → Chapter 5, Lesson 3 | Hands-on practice, start skill draft

### ⏸️ Breaks
- 2:45 PM: 15-min break
- 5:42-7:05 PM: Maghrib prayer + Bazar/household

### 🎯 Today's Goal
> Complete Chapter 5, Lesson 3 reading and create outline for first A1 skill

### 📝 Notes
- Post-Fajr skipped (woke after Fajr)
- Medium energy: continuing current lesson, no new chapter
```
