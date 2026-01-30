---
name: clawdhub-submit
description: Submit skills to ClawdHub (clawdhub.com). Use when packaging and submitting a Clawdbot skill for public distribution, or when checking existing submissions on ClawdHub.
---

# ClawdHub Submission

Submit skills to [ClawdHub](https://clawdhub.com) for community distribution.

## Prerequisites

- ClawdHub account with API key configured
- Skill must have valid `SKILL.md` with frontmatter (`name`, `description`)

## Workflow

### 1. Validate Skill Structure

Check the skill directory:
```
skill-name/
├── SKILL.md (required - with name/description frontmatter)
├── scripts/      (optional)
├── references/   (optional)
└── assets/       (optional)
```

### 2. Package the Skill

Create a `.skill` file (zip with .skill extension):

```bash
cd /path/to/skill-parent
zip -r skill-name.skill skill-name/
```

### 3. Submit to ClawdHub

```bash
curl -X POST https://clawdhub.com/api/skills/submit \
  -H "Authorization: Bearer $CLAWDHUB_API_KEY" \
  -F "skill=@skill-name.skill" \
  -F "visibility=public"
```

Options:
- `visibility`: `public` | `private` | `unlisted`
- `tags`: comma-separated list (e.g., `automation,discord,productivity`)

### 4. Verify Submission

```bash
curl https://clawdhub.com/api/skills/mine \
  -H "Authorization: Bearer $CLAWDHUB_API_KEY"
```

## Validation Checklist

Before submitting:
- [ ] `SKILL.md` has valid YAML frontmatter with `name` and `description`
- [ ] Description explains what the skill does AND when to use it
- [ ] No sensitive data (API keys, credentials, personal info)
- [ ] Scripts tested and working
- [ ] References are relevant and concise

## Common Issues

**"Invalid frontmatter"**: Ensure SKILL.md starts with `---`, has `name:` and `description:`, ends with `---`

**"Skill too large"**: Max 10MB. Move large assets to external hosting and reference URLs.

**"Name taken"**: Choose a unique name or namespace it (e.g., `liet-my-skill`)
