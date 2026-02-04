# Advanced Conversion Patterns

## Complex Command Conversions

### Command with Multiple Tool References

**Source (Claude commands/analyze.md):**
```markdown
---
name: analyze
description: Analyze codebase structure
allowed-tools: ["Glob", "Grep", "Read"]
---

Analyze the codebase structure:

1. Use Glob to find all source files matching the pattern
2. Use Grep to search for specific patterns
3. Use Read to examine key files

Provide a summary of:
- File organization
- Key patterns found
- Recommendations
```

**Target (Gemini commands/analyze.toml):**
```toml
description = "Analyze codebase structure"
prompt = """
Analyze the codebase structure.

## Source Files
@{src/}

## Key Configuration
@{package.json}
@{tsconfig.json}

Provide a summary of:
- File organization
- Key patterns found
- Recommendations
"""
```

**Conversion notes:**
- Replace tool instructions with direct file injection
- Use `@{directory/}` for recursive directory inclusion
- Specify key files explicitly

### Command with Dynamic Content

**Source (Claude commands/commit.md):**
```markdown
---
name: commit
description: Generate commit message
allowed-tools: ["Bash"]
---

Generate a conventional commit message.

First, run `git diff --staged` to see the changes.
Then analyze and create an appropriate commit message.
```

**Target (Gemini commands/commit.toml):**
```toml
description = "Generate commit message from staged changes"
prompt = """
Generate a Conventional Commit message for these staged changes:

```diff
!{git diff --staged}
```

Format: type(scope): description

Types: feat, fix, docs, style, refactor, test, chore
"""
```

### Command with Arguments and Context

**Source (Claude commands/test.md):**
```markdown
---
name: test
description: Generate tests for a component
argument-hint: "<component-path>"
allowed-tools: ["Read", "Write"]
---

Generate comprehensive tests for the specified component.

Read the component file and analyze its structure.
Create tests covering:
- Happy path scenarios
- Edge cases
- Error handling

Follow the testing patterns in the codebase.
```

**Target (Gemini commands/test.toml):**
```toml
description = "Generate tests for a component"
prompt = """
Generate comprehensive tests for this component.

## Component to Test
@{{{args}}}

## Existing Test Patterns
@{tests/}

Create tests covering:
- Happy path scenarios
- Edge cases
- Error handling

Follow the patterns found in existing tests.
"""
```

## Skill Consolidation Patterns

### Multiple Skills with Overlapping Content

**Source structure:**
```
skills/
├── code-style/
│   └── SKILL.md
├── testing/
│   └── SKILL.md
└── documentation/
    └── SKILL.md
```

**Target (single GEMINI.md):**
```markdown
# Development Guidelines

## Code Style

[Content from code-style/SKILL.md, stripped of frontmatter and tool instructions]

### Key Principles
- Use consistent formatting
- Follow naming conventions
- Keep functions small

## Testing Practices

[Content from testing/SKILL.md]

### Test Structure
- Arrange-Act-Assert pattern
- Descriptive test names
- Isolated test cases

## Documentation Standards

[Content from documentation/SKILL.md]

### Documentation Requirements
- JSDoc for public APIs
- README for each module
- Changelog maintenance
```

### Skills with Reference Files

**Source structure:**
```
skills/api-development/
├── SKILL.md
└── references/
    ├── endpoints.md
    └── schemas.md
```

**Target options:**

**Option A - Inline everything:**
```markdown
# API Development Guidelines

[SKILL.md content]

## API Endpoints Reference

[endpoints.md content]

## Data Schemas

[schemas.md content]
```

**Option B - Separate context files:**
Create multiple GEMINI.md files in extension:
```
extension/
├── GEMINI.md              # Main context
├── api-endpoints.md       # Detailed reference
└── schemas.md            # Schema definitions
```

Note: Only `GEMINI.md` (or `contextFileName`) loads automatically. Additional files must be explicitly referenced using `@{...}` in commands.

## Agent to Command Conversions

### Review Agent → Review Command

**Source (Claude agents/code-reviewer.md):**
```markdown
---
description: Expert code reviewer that analyzes code quality
tools: ["Read", "Grep", "Glob"]
model: sonnet
whenToUse: |
  Use when user asks to review code, check quality, or analyze for bugs
---

You are an expert code reviewer with deep knowledge of software engineering best practices.

When reviewing code:
1. Check for code smells and anti-patterns
2. Identify potential bugs
3. Assess readability and maintainability
4. Suggest improvements

Provide specific, actionable feedback with line references.
```

**Target (Gemini commands/review.toml):**
```toml
description = "Expert code review for quality, bugs, and improvements"
prompt = """
You are an expert code reviewer with deep knowledge of software engineering best practices.

When reviewing this code:
1. Check for code smells and anti-patterns
2. Identify potential bugs
3. Assess readability and maintainability
4. Suggest improvements

Provide specific, actionable feedback with line references.

Code to review:
{{args}}
"""
```

**Plus GEMINI.md context section:**
```markdown
## Code Review Standards

When performing code reviews, apply these principles:
- Focus on logic and correctness over style
- Consider edge cases and error handling
- Evaluate test coverage needs
- Check for security vulnerabilities
```

### Interactive Agent → Multiple Commands

**Source (Claude agents/assistant.md):**
```markdown
---
description: Development assistant for various tasks
tools: ["Read", "Write", "Bash", "Grep"]
---

You are a development assistant. Help with:
- Writing code
- Debugging issues
- Explaining concepts
- Generating tests
```

**Target - Multiple commands:**

`commands/debug.toml`:
```toml
description = "Debug an issue in code"
prompt = """
Help debug this issue:

{{args}}

Analyze the problem and suggest solutions.
"""
```

`commands/explain.toml`:
```toml
description = "Explain a concept or code"
prompt = """
Explain this concept or code clearly:

{{args}}

Provide examples where helpful.
"""
```

## Hook Migration Patterns

### Validation Hook → Documentation

**Source (Claude hooks/hooks.json):**
```json
{
  "PreToolUse": [{
    "matcher": "Write",
    "hooks": [{
      "type": "prompt",
      "prompt": "Validate that the file being written follows our coding standards. Check for proper formatting and naming conventions."
    }]
  }]
}
```

**Target:** Cannot be directly converted. Document in README:

```markdown
## Manual Validation Required

This extension was converted from a Claude plugin that included automated validation hooks.

### Original Validation Rules

Before writing files, the original plugin validated:
- Proper formatting (run `npm run format` before commits)
- Naming conventions (camelCase for functions, PascalCase for classes)

### Recommended Workflow

1. Run linter before commits: `npm run lint`
2. Use pre-commit hooks via husky
3. Enable format-on-save in your IDE
```

### Notification Hook → Documentation

**Source (Claude hooks/hooks.json):**
```json
{
  "Notification": [{
    "matcher": ".*",
    "hooks": [{
      "type": "command",
      "command": "notify-send 'Claude' 'Task completed'"
    }]
  }]
}
```

**Target:** Not supported. Document:

```markdown
## Notifications

The original plugin sent desktop notifications on task completion.
Gemini CLI does not support automatic notifications.

### Alternative
Use terminal-notifier or similar tools manually after commands.
```

## MCP Server Migrations

### Complex Server Configuration

**Source (Claude .mcp.json):**
```json
{
  "mcpServers": {
    "database": {
      "command": "node",
      "args": [
        "${CLAUDE_PLUGIN_ROOT}/servers/db-server.js",
        "--config",
        "${CLAUDE_PLUGIN_ROOT}/config/db.json"
      ],
      "env": {
        "DATABASE_URL": "${DATABASE_URL}",
        "MAX_CONNECTIONS": "10",
        "DEBUG": "true"
      }
    },
    "api-gateway": {
      "command": "python",
      "args": ["-m", "api_server", "--port", "3000"],
      "env": {
        "API_KEY": "${API_KEY}"
      }
    }
  }
}
```

**Target (gemini-extension.json):**
```json
{
  "name": "my-extension",
  "mcpServers": {
    "database": {
      "command": "node",
      "args": [
        "${extensionPath}/servers/db-server.js",
        "--config",
        "${extensionPath}/config/db.json"
      ],
      "env": {
        "DATABASE_URL": "${DATABASE_URL}",
        "MAX_CONNECTIONS": "10",
        "DEBUG": "true"
      }
    },
    "api-gateway": {
      "command": "python",
      "args": ["-m", "api_server", "--port", "3000"],
      "env": {
        "API_KEY": "${API_KEY}"
      }
    }
  },
  "settings": [
    {
      "name": "DATABASE_URL",
      "description": "Database connection URL",
      "sensitive": true
    },
    {
      "name": "API_KEY",
      "description": "API gateway authentication key",
      "sensitive": true
    }
  ]
}
```

**Key changes:**
- `${CLAUDE_PLUGIN_ROOT}` → `${extensionPath}`
- Added `settings` array for sensitive env vars
- Structure otherwise identical
