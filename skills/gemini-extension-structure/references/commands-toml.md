# Gemini CLI Custom Commands TOML Format

## Overview

Custom commands in Gemini CLI are defined using TOML files. These commands provide shortcuts for repetitive tasks and complex prompts.

## File Locations

### Discovery Hierarchy

1. **User Commands (Global):** `~/.gemini/commands/`
   - Available in any project
   - Lower precedence than project commands

2. **Project Commands (Local):** `<project>/.gemini/commands/`
   - Specific to current project
   - Can be version controlled
   - Override global commands with same name

3. **Extension Commands:** `<extension>/commands/`
   - Lowest precedence
   - Prefixed with extension name on conflicts

### Naming Convention

| File Path | Command Name |
|-----------|--------------|
| `commands/test.toml` | `/test` |
| `commands/review.toml` | `/review` |
| `commands/git/commit.toml` | `/git:commit` |
| `commands/api/test/health.toml` | `/api:test:health` |

**Namespace separator:** Use directories to create namespaced commands with `:` separator.

## TOML Structure

### Basic Format

```toml
# Required field
prompt = "Your prompt text here"

# Optional field
description = "Brief description for /help menu"
```

### Required: prompt

The main instruction sent to the model when command executes.

**Single line:**
```toml
prompt = "Explain this code briefly"
```

**Multi-line (recommended):**
```toml
prompt = """
You are an expert code reviewer.

Review the following code for:
1. Code quality
2. Potential bugs
3. Performance issues

Provide actionable feedback.
"""
```

### Optional: description

Short description shown in `/help` menu. If omitted, generated from filename.

```toml
description = "Reviews code for quality and bugs"
```

## Dynamic Content

### Arguments: {{args}}

Capture user input after the command:

```toml
description = "Generate a unit test for a requirement"
prompt = """
You are an expert test engineer.
Write a comprehensive unit test using Jest.

Requirement: {{args}}
"""
```

**Usage:** `/test:gen "User login with email validation"`

The `{{args}}` placeholder is replaced with: `User login with email validation`

### Shell Command Injection: !{...}

Execute shell commands and inject output:

```toml
description = "Generate commit message from staged changes"
prompt = """
Generate a Conventional Commit message for:

```diff
!{git diff --staged}
```
"""
```

**Security:** Gemini CLI prompts for confirmation before executing shell commands.

### File/Directory Injection: @{...}

Inject file or directory contents:

**Single file:**
```toml
prompt = """
Review this code:

@{src/main.py}
"""
```

**Directory (recursive):**
```toml
prompt = """
Analyze this project structure:

@{src/}
"""
```

**Note:** Respects `.gitignore` and `.geminiignore` if enabled.

### Processing Order

Content is processed in this order:
1. `@{...}` - File/directory injection
2. `!{...}` - Shell command execution
3. `{{args}}` - Argument substitution

## Complete Examples

### Simple Review Command

```toml
# commands/review.toml
description = "Quick code review"
prompt = """
Review this code for bugs and improvements:

{{args}}
"""
```

### Git Commit Generator

```toml
# commands/git/commit.toml
description = "Generate commit message from staged changes"
prompt = """
Generate a Conventional Commit message.

Rules:
- Use format: type(scope): description
- Types: feat, fix, docs, style, refactor, test, chore
- Keep under 72 characters
- Be specific and concise

Staged changes:
```diff
!{git diff --staged}
```
"""
```

### Code Explanation

```toml
# commands/explain.toml
description = "Explain code in detail"
prompt = """
Explain this code in detail:
- What it does
- How it works
- Key patterns used
- Potential improvements

Code:
{{args}}
"""
```

### Test Generator with Context

```toml
# commands/test/gen.toml
description = "Generate tests for a file"
prompt = """
Generate comprehensive unit tests for this code.

Use Jest framework with:
- describe/it blocks
- Clear test names
- Edge cases
- Mock dependencies as needed

Code to test:
@{{{args}}}
"""
```

**Usage:** `/test:gen src/utils/validate.js`

### PR Review

```toml
# commands/pr/review.toml
description = "Review current PR changes"
prompt = """
Review the following PR changes:

## Changed Files
!{git diff --name-only HEAD~1}

## Detailed Changes
!{git diff HEAD~1}

Provide:
1. Summary of changes
2. Potential issues
3. Suggestions for improvement
4. Overall assessment
"""
```

### Component Scaffolder

```toml
# commands/scaffold/react.toml
description = "Scaffold a React component"
prompt = """
Create a React component with the following:
- TypeScript
- Functional component with hooks
- Props interface
- Basic styling (CSS modules)
- Unit test file

Component name: {{args}}

Follow the patterns in:
@{src/components/Button/}
"""
```

## Best Practices

### Prompt Writing

1. **Be specific:** Clear instructions produce better results
2. **Use roles:** "You are an expert..." helps set context
3. **Provide examples:** Show expected format when relevant
4. **Structure output:** Use numbered lists or sections

### Organization

1. **Use namespaces:** Group related commands in directories
2. **Descriptive names:** `review-pr.toml` not `rp.toml`
3. **Keep prompts focused:** One purpose per command
4. **Version control project commands:** Share with team

### Security

1. **Review shell commands:** `!{...}` executes real commands
2. **Use confirmation prompts:** Enabled by default for safety
3. **Avoid destructive commands:** Don't include `rm -rf` in templates

## Extension Commands

Extension commands follow the same format but:
- Live in extension's `commands/` directory
- Have lowest precedence
- Get prefixed on conflicts (e.g., `/ext-name.command`)

```
my-extension/
├── gemini-extension.json
└── commands/
    ├── review.toml
    └── test/
        └── unit.toml
```

Results in `/review` and `/test:unit` commands (or `/my-extension.review` if conflict exists).
