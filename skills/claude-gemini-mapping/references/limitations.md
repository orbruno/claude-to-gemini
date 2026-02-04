# Conversion Limitations

## Features Without Gemini Equivalents

### 1. Agents

**Claude feature:** Autonomous agents with specific triggering conditions, dedicated models, and tool restrictions.

**Gemini status:** No direct equivalent.

**Workaround:**
- Convert agent knowledge → GEMINI.md context sections
- Convert agent actions → Custom TOML commands
- Document triggering conditions in README

**What's lost:**
- Automatic agent selection based on context
- Agent-specific model selection
- Autonomous multi-step execution
- Agent-specific tool restrictions

### 2. Event-Driven Hooks

**Claude feature:** Hooks that trigger on events (PreToolUse, PostToolUse, Stop, SessionStart, etc.)

**Gemini status:** Only `excludeTools` and `coreTools` for restrictions.

**Partially convertible:**
- Tool blocking → `excludeTools`
- Tool allowlisting → `coreTools`

**Not convertible:**
- Custom validation logic
- Prompt-based hooks
- Notification hooks
- Session lifecycle hooks
- Post-execution hooks

**Workaround:**
- Document validation rules in GEMINI.md
- Use external tools (git hooks, linters)
- Create manual checklists

### 3. Skill Auto-Triggering

**Claude feature:** Skills automatically activate based on description matching.

**Gemini status:** GEMINI.md always loaded; no conditional activation.

**Impact:**
- All context always in memory
- No progressive disclosure
- Potentially larger context window usage

**Workaround:**
- Keep GEMINI.md focused
- Use commands to load additional context
- Split into multiple specialized extensions

### 4. Plugin Metadata

**Claude feature:** Rich metadata (description, author, homepage, keywords).

**Gemini status:** Only `name` and `version` supported.

**Workaround:**
- Create comprehensive README.md
- Include metadata as comments in gemini-extension.json

### 5. Tool-Specific Instructions

**Claude feature:** Skills/commands can include specific tool usage instructions.

**Gemini status:** Different tool syntax and capabilities.

**Mapping required:**
| Claude Tool | Gemini Equivalent |
|-------------|-------------------|
| Read | `@{file}` injection |
| Glob | Directory listing in prompt |
| Grep | `!{grep ...}` shell injection |
| Bash | `!{command}` shell injection |
| Write | Agent writes directly |
| Edit | Agent edits directly |

### 6. Allowed-Tools Restrictions

**Claude feature:** Commands can specify which tools are permitted.

**Gemini status:** No per-command tool restrictions.

**Impact:**
- Cannot limit command scope
- Agent has full tool access

**Workaround:**
- Use `coreTools` at extension level
- Document expected tool usage in prompts

## Partial Conversions

### Command Arguments

**Claude:** `argument-hint` provides hint text.

**Gemini:** No native hint support.

**Workaround:**
- Include usage example in description
- Document in README

### Model Selection

**Claude:** Agents/commands can specify model (sonnet, opus, haiku).

**Gemini:** Uses configured model; no per-command override.

**Workaround:**
- Document model recommendations
- User must configure appropriate model

### Namespaced Commands

**Claude:** Commands named by file (e.g., `review.md` → `/review`).

**Gemini:** Same pattern (e.g., `review.toml` → `/review`).

**Note:** Directory structure creates namespaces:
- `commands/git/commit.toml` → `/git:commit`

## Structural Differences

### Context Loading

| Aspect | Claude | Gemini |
|--------|--------|--------|
| Skill loading | On-demand by description match | Always (GEMINI.md) |
| Multiple contexts | Multiple SKILL.md files | Single GEMINI.md (or multiple with explicit loading) |
| Progressive disclosure | Built-in | Manual via commands |

### Configuration Files

| Claude | Gemini |
|--------|--------|
| `.claude-plugin/plugin.json` | `gemini-extension.json` (root) |
| `hooks/hooks.json` | Inline in manifest |
| `.mcp.json` | Inline in manifest |

### Path Variables

| Claude | Gemini |
|--------|--------|
| `${CLAUDE_PLUGIN_ROOT}` | `${extensionPath}` |
| (none) | `${workspacePath}` |
| (none) | `${/}` (path separator) |

## Conversion Checklist

When converting, verify these aspects:

### Must Convert
- [ ] plugin.json → gemini-extension.json
- [ ] Commands: .md → .toml format
- [ ] Path variables: CLAUDE_PLUGIN_ROOT → extensionPath
- [ ] MCP servers: Move to manifest mcpServers

### Should Convert
- [ ] Skills → GEMINI.md sections
- [ ] Hook restrictions → excludeTools
- [ ] Agents → Commands + context

### Cannot Convert (Document Instead)
- [ ] Complex hook logic
- [ ] Agent auto-triggering
- [ ] Notification hooks
- [ ] Session lifecycle hooks
- [ ] Per-command tool restrictions
- [ ] Model selection

### Post-Conversion Tasks
- [ ] Create comprehensive README
- [ ] Document manual workflows
- [ ] Test all commands
- [ ] Verify MCP connections
- [ ] Validate extension with `gemini extensions`
