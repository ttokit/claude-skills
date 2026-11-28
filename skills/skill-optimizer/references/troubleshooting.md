# Troubleshooting Guide

Based on "The Complete Guide to Building Skills for Claude" (Chapter 5, p.25-27)

## Skill Won't Upload

### Error: "Could not find SKILL.md in uploaded folder"

**Cause:** File not named exactly SKILL.md

**Solution:**
- Rename to SKILL.md (case-sensitive)
- Verify with: `ls -la` should show SKILL.md

### Error: "Invalid frontmatter"

**Cause:** YAML formatting issue

**Common mistakes:**

```yaml
# Wrong - missing delimiters
name: my-skill
description: Does things

# Wrong - unclosed quotes
name: my-skill
description: "Does things

# Correct
---
name: my-skill
description: Does things
---
```

### Error: "Invalid skill name"

**Cause:** Name has spaces or capitals

```yaml
# Wrong
name: My Cool Skill

# Correct
name: my-cool-skill
```

---

## Skill Doesn't Trigger

**Symptom:** Skill never loads automatically

**Fix:** Revise your description field. See description-writing.md for good/bad examples.

### Quick Checklist

- Is it too generic? ("Helps with projects" won't work)
- Does it say when to use it, in terms a user's request would match?
- Does it mention relevant file types if applicable?

### Debugging Approach

Ask Claude: "When would you use the [skill name] skill?" Claude will quote the description back. Adjust based on what's missing.

---

## Skill Triggers Too Often

**Symptom:** Skill loads for unrelated queries

### Solutions

#### 1. Add Negative Triggers

```yaml
description: Advanced data analysis for CSV files. Use for statistical modeling, regression, clustering. Do NOT use for simple data exploration (use data-viz skill instead).
```

#### 2. Be More Specific

```yaml
# Too broad
description: Processes documents

# More specific
description: Processes PDF legal documents for contract review
```

#### 3. Clarify Scope

```yaml
description: PayFlow payment processing for e-commerce. Use specifically for online payment workflows, not for general financial queries.
```

---

## MCP Connection Issues

**Symptom:** Skill loads but MCP calls fail

### Checklist

1. **Verify MCP server is connected**
   - Claude.ai: Settings > Extensions > [Your Service]
   - Should show "Connected" status

2. **Check authentication**
   - API keys valid and not expired
   - Proper permissions/scopes granted
   - OAuth tokens refreshed

3. **Test MCP independently**
   - Ask Claude to call MCP directly (without skill)
   - "Use [Service] MCP to fetch my projects"
   - If this fails, issue is MCP not skill

4. **Verify tool names**
   - Skill references correct MCP tool names
   - Check MCP server documentation
   - Tool names are case-sensitive

---

## Instructions Not Followed

**Symptom:** Skill loads but Claude doesn't follow instructions

### Common Causes

#### 1. Instructions Too Verbose

- Keep instructions concise
- Use bullet points and numbered lists
- Move detailed reference to separate files

#### 2. Instructions Buried

- Put critical instructions at the top
- Use `## Important` or `## Critical` headers
- Repeat key points if needed

#### 3. Ambiguous Language

```markdown
# Bad
Make sure to validate things properly

# Good
CRITICAL: Before calling create_project, verify:
- Project name is non-empty
- At least one team member assigned
- Start date is not in the past
```

**Advanced technique:** For critical validations, consider bundling a script that performs the checks programmatically rather than relying on language instructions. Code is deterministic; language interpretation isn't.

#### 4. Model "Laziness"

Add explicit encouragement:

```markdown
## Performance Notes
- Take your time to do this thoroughly
- Quality is more important than speed
- Do not skip validation steps
```

Note: Adding this to user prompts is more effective than in SKILL.md

---

## Large Context Issues

**Symptom:** Skill seems slow or responses degraded

### Causes

- Skill content too large
- Too many skills enabled simultaneously
- All content loaded instead of progressive disclosure

### Solutions

#### 1. Optimize SKILL.md Size

- Move detailed docs to references/
- Link to references instead of inline
- Keep SKILL.md under 5,000 words

#### 2. Reduce Enabled Skills

- Evaluate if you have more than 20-50 skills enabled simultaneously
- Recommend selective enablement
- Consider skill "packs" for related capabilities

---

## Quick Diagnosis Table

| Symptom | Likely Cause | Solution |
|---------|--------------|----------|
| Won't upload | File naming | Check SKILL.md exact spelling |
| Invalid frontmatter | YAML syntax | Check delimiters, quotes |
| Never triggers | Vague description | State when to use it more specifically |
| Triggers too much | Broad description | Add scope limits, negative triggers |
| MCP calls fail | Connection issue | Test MCP independently |
| Instructions ignored | Buried/verbose | Move critical info to top |
| Slow/degraded | Too much content | Split to references/ |
