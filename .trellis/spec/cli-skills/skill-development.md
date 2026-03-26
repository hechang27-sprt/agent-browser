# Skill Development

Documentation of AI agent skill patterns from `skills/` directory.

## SKILL.md Format

Skills are defined in `SKILL.md` files with YAML frontmatter:

```yaml
---
name: skill-name
description: When to use this skill. Trigger phrases include "do X", "use Y".
allowed-tools: Bash(agent-browser:*), Bash(npx agent-browser:*)
---
```

### Frontmatter Fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Unique identifier for the skill |
| `description` | Yes | Describes when to use this skill, including trigger phrases |
| `allowed-tools` | Yes | List of allowed Bash commands |

### allowed-tools Format

```yaml
allowed-tools: Bash(agent-browser:*), Bash(npx agent-browser:*)
```

The format is `Bash(command:* glob pattern)` where:
- `agent-browser:*` allows all `agent-browser` subcommands
- `agent-browser:open`, `agent-browser:snapshot` allows specific commands
- Multiple patterns can be comma-separated

## Skill Directory Structure

```
skills/
|-- {skill-name}/
|   |-- SKILL.md                    # Main skill definition
|   |-- references/                 # Reference documentation
|   |   |-- topic1.md
|   |   |-- topic2.md
|   |-- templates/                  # Reusable workflow scripts
|   |   |-- workflow1.sh
|   |   |-- workflow2.sh
```

## Example: agent-browser Skill

From `skills/agent-browser/SKILL.md`:

```yaml
---
name: agent-browser
description: Browser automation CLI for AI agents. Use when the user needs to interact with websites, including navigating pages, filling forms, clicking buttons, taking screenshots, extracting data, testing web apps, or automating any browser task. Triggers include requests to "open a website", "fill out a form", "click a button", "take a screenshot", "scrape data from a page", "test this web app", "login to a site", "automate browser actions", or any task requiring programmatic web interaction.
allowed-tools: Bash(npx agent-browser:*), Bash(agent-browser:*)
---
```

## Example: dogfood Skill

From `skills/dogfood/SKILL.md`:

```yaml
---
name: dogfood
description: Systematically explore and test a web application to find bugs, UX issues, and other problems. Use when asked to "dogfood", "QA", "exploratory test", "find issues", "bug hunt", "test this app/site/platform", or review the quality of a web application.
allowed-tools: Bash(agent-browser:*), Bash(npx agent-browser:*)
---
```

## Template Script Pattern

From `skills/agent-browser/templates/form-automation.sh`:

```bash
#!/bin/bash
# Template: Form Automation Workflow
# Purpose: Fill and submit web forms with validation
# Usage: ./form-automation.sh <form-url>
#
# This template demonstrates the snapshot-interact-verify pattern:
# 1. Navigate to form
# 2. Snapshot to get element refs
# 3. Fill fields using refs
# 4. Submit and verify result
#
# Customize: Update the refs (@e1, @e2, etc.) based on your form's snapshot output

set -euo pipefail

FORM_URL="${1:?Usage: $0 <form-url>}"

echo "Form automation: $FORM_URL"

# Step 1: Navigate to form
agent-browser open "$FORM_URL"
agent-browser wait --load networkidle

# Step 2: Snapshot to discover form elements
echo ""
echo "Form structure:"
agent-browser snapshot -i

# Step 3: Fill form fields (customize these refs based on snapshot output)
# agent-browser fill @e1 "Test User"
# agent-browser click @e3  # Submit button

# Step 4: Wait for submission
# agent-browser wait --load networkidle
# agent-browser wait --url "**/success"

# Step 5: Verify result
echo ""
echo "Result:"
agent-browser get url
agent-browser snapshot -i

# Cleanup
agent-browser close
echo "Done"
```

## Template Best Practices

1. **Use `set -euo pipefail`** - Fail on errors, undefined vars, and pipe failures
2. **Use `${var:?error}`** - Required arguments with clear error messages
3. **Use named parameters** - `${PARAM_NAME}` for required, `${PARAM_NAME:-default}` for optional
4. **Include usage comment** - Document script purpose and usage at top
5. **Include steps** - Numbered steps for the workflow pattern
6. **Provide commented examples** - Show common usage with `#` comments
7. **Always close session** - `agent-browser close` at the end

## Reference Documentation Pattern

References are Markdown files that document specific topics:

```markdown
# Topic Name

## When to Use This

## Common Patterns

### Pattern 1

\`\`\`bash
agent-browser command --flag value
\`\`\`

## Troubleshooting
```

## Skill Invocation

AI agents invoke skills based on:
1. **Trigger phrases** in the description (e.g., "fill out a form", "click a button")
2. **Direct skill name** matching
3. **Tool request** matching (when agent requests `agent-browser:*`)

## Key Conventions (from AGENTS.md)

- Use **pnpm** (not npm/yarn) for npm operations
- **No emojis** in code, output, or documentation
- Unicode symbols (checkmark, cross, arrow) are acceptable
- CLI flags must use **kebab-case** (e.g., `--auto-connect`)

## Deep-Dive Reference Table

From `skills/agent-browser/SKILL.md`:

| Reference | When to Use |
|-----------|-------------|
| `references/commands.md` | Full command reference with all options |
| `references/snapshot-refs.md` | Ref lifecycle, invalidation rules, troubleshooting |
| `references/session-management.md` | Parallel sessions, state persistence, concurrent scraping |
| `references/authentication.md` | Login flows, OAuth, 2FA handling, state reuse |
| `references/video-recording.md` | Recording workflows for debugging and documentation |
| `references/profiling.md` | Chrome DevTools profiling for performance analysis |
| `references/proxy-support.md` | Proxy configuration, geo-testing, rotating proxies |

## Creating a New Skill

1. Create `skills/{skill-name}/SKILL.md` with frontmatter
2. Create `skills/{skill-name}/references/` for documentation
3. Create `skills/{skill-name}/templates/` for reusable scripts
4. Use descriptive trigger phrases in description
5. Follow existing skill patterns for structure
