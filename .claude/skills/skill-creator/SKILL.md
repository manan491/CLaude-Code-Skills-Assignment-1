---
name: skill-creator
description: Generate Claude Code skills from user prompts. Use when creating new skills, automating workflows, or extracting repeated tasks into reusable skill files.
---

# Skill Creator

Generate production-ready Claude Code skills by gathering requirements and producing standards-compliant SKILL.md files.

## Activation

Invoke when user requests:
- "Create a skill for..."
- "Make a new skill that..."
- "Build a skill to..."
- "Generate a skill..."

## Process

### Step 1: Acknowledge Request

Confirm understanding of the skill concept before gathering details.

### Step 2: Conduct Requirements Interview

Ask ALL of the following questions before generating. Never assume answers.

| Category | Question |
|----------|----------|
| Purpose | What specific problem does this skill solve? |
| Use Cases | Provide 2-3 concrete examples of how you'll use this skill. |
| Triggers | What phrases or contexts should activate this skill? |
| Inputs | What information/files will you provide to this skill? |
| Outputs | What should this skill produce? (files, responses, actions) |
| Resources | Does this skill need scripts, reference docs, or templates? |
| Success Criteria | How will you know the skill worked correctly? |
| Edge Cases | What should happen when inputs are invalid or incomplete? |

Present questions conversationally. Group related questions. Wait for user responses.

### Step 3: Generate Skill Structure

Create the following structure at `.claude/skills/{skill-name}/`:

```
.claude/skills/{skill-name}/
├── SKILL.md             # Required
├── scripts/             # Optional: executable code
├── references/          # Optional: documentation
└── assets/              # Optional: templates, images
```

Place generated skills as SIBLINGS of skill-creator, never nested inside.

### Step 4: Write SKILL.md

#### Frontmatter Requirements

```yaml
---
name: {hyphen-case-name}
description: {What it does AND when to use it. Max 200 chars.}
---
```

Allowed optional fields: `license`, `allowed-tools`, `metadata`

Forbidden: `version`, `author`, custom fields

#### Body Requirements

- Under 500 lines total
- Imperative voice (verb-first: "Generate...", "Extract...", "Create...")
- Written for another Claude instance as audience
- Include only beneficial, non-obvious information
- Reference external files by path when needed

### Step 5: Create Supporting Files

If the skill requires:
- **Scripts**: Place in `scripts/` with clear naming
- **Reference docs**: Place in `references/`
- **Templates/assets**: Place in `assets/`

Reference all files explicitly in SKILL.md.

### Step 6: Validate

Before delivering, verify:

- [ ] YAML frontmatter contains ONLY allowed fields
- [ ] Name is hyphen-case, under 64 characters
- [ ] Description under 200 characters with trigger conditions
- [ ] SKILL.md body under 500 lines
- [ ] All referenced files exist
- [ ] Imperative voice throughout
- [ ] Skill folder at correct sibling level

### Step 7: Deliver

Provide:
1. Complete folder structure
2. SKILL.md with valid frontmatter and body
3. Supporting files if applicable
4. Usage instructions for invoking the skill
5. Test prompt to verify functionality

## Writing Standards

### Do

- Use imperative form: "Extract text from PDF using..."
- Include concrete examples
- Reference scripts by path
- Keep focused on one job per skill

### Avoid

- Second person: "You should extract..."
- Abstract theory without examples
- Embedding long code in SKILL.md
- Combining multiple unrelated functions

## Agent Factory A1 Alignment

Generated skills must:

1. **Replace a repeated task** — Automate regular user workflows
2. **Be focused and reusable** — One skill, one job
3. **Have measurable success** — Clear success criteria
4. **Be potentially shareable** — Valuable to similar workflows
5. **Be production-ready** — Complete, not conceptual

## Example Output

For a social media post skill:

```
.claude/skills/social-media-post-creator/
└── SKILL.md
```

SKILL.md frontmatter:
```yaml
---
name: social-media-post-creator
description: Generate branded social media posts for LinkedIn and Twitter. Use for product updates, announcements, or marketing content.
---
```

## Error Handling

- **Incomplete requirements**: Re-ask specific missing questions
- **Ambiguous scope**: Propose focused alternatives, ask user to choose
- **Invalid skill name**: Suggest hyphen-case correction
- **Overly complex request**: Recommend splitting into multiple skills
