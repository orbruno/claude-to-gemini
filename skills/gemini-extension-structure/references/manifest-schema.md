# gemini-extension.json Complete Schema Reference

## Full Schema Definition

```json
{
  "name": "string (required)",
  "version": "string (optional)",
  "mcpServers": {
    "server-name": {
      "command": "string",
      "args": ["array", "of", "strings"],
      "cwd": "string (optional)",
      "env": {
        "VAR_NAME": "value or ${VAR_NAME}"
      }
    }
  },
  "contextFileName": "string (optional, defaults to GEMINI.md)",
  "excludeTools": ["array", "of", "tool names or patterns"],
  "coreTools": ["array", "of", "allowed tools"],
  "settings": [
    {
      "name": "string",
      "description": "string",
      "sensitive": "boolean (optional)"
    }
  ]
}
```

## Property Reference

### name (required)

**Type:** string
**Description:** Unique identifier for the extension
**Requirements:**
- Lowercase letters, numbers, and dashes only
- Must match the extension directory name
- Used for conflict resolution and CLI references

**Examples:**
```json
"name": "my-extension"
"name": "code-review-tool"
"name": "api-docs-generator"
```

### version (optional)

**Type:** string
**Description:** Semantic version of the extension
**Format:** MAJOR.MINOR.PATCH

**Examples:**
```json
"version": "1.0.0"
"version": "0.2.3"
```

### mcpServers (optional)

**Type:** object
**Description:** Map of MCP server configurations

**Server Configuration Properties:**
- `command`: Executable to run (e.g., "node", "python", "npx")
- `args`: Array of command-line arguments
- `cwd`: Working directory for the server (optional)
- `env`: Environment variables (supports variable substitution)

**Example:**
```json
"mcpServers": {
  "database-server": {
    "command": "node",
    "args": ["${extensionPath}/servers/db-server.js"],
    "cwd": "${extensionPath}",
    "env": {
      "DATABASE_URL": "${DATABASE_URL}",
      "DEBUG": "true"
    }
  },
  "api-server": {
    "command": "python",
    "args": ["-m", "api_server", "--port", "3000"],
    "env": {
      "API_KEY": "${API_KEY}"
    }
  }
}
```

**Precedence:** If both an extension and `settings.json` configure a server with the same name, `settings.json` takes precedence.

### contextFileName (optional)

**Type:** string
**Default:** "GEMINI.md"
**Description:** Name of the context file to load from the extension directory

**Examples:**
```json
"contextFileName": "GEMINI.md"
"contextFileName": "CONTEXT.md"
"contextFileName": "instructions.md"
```

**Behavior:** If omitted and a `GEMINI.md` file exists in the extension directory, it will be loaded automatically.

### excludeTools (optional)

**Type:** array of strings
**Description:** Tools to block from model access

**Formats:**
- Full tool name: `"run_shell_command"` - blocks entire tool
- Command-specific: `"run_shell_command(rm -rf)"` - blocks specific command pattern

**Examples:**
```json
"excludeTools": [
  "run_shell_command",
  "file_delete"
]
```

```json
"excludeTools": [
  "run_shell_command(rm -rf)",
  "run_shell_command(sudo)",
  "run_shell_command(chmod 777)"
]
```

### coreTools (optional)

**Type:** array of strings
**Description:** Restrict agent to only these approved tools

**Example:**
```json
"coreTools": [
  "file_read",
  "file_write",
  "run_shell_command(ls -l)",
  "run_shell_command(git status)"
]
```

**Note:** `excludeTools` takes precedence over `coreTools` for conflict resolution.

### settings (optional)

**Type:** array of setting objects
**Description:** User-configurable settings prompted during installation

**Setting Object Properties:**
- `name`: Environment variable name
- `description`: User-facing description
- `sensitive`: If true, obfuscates input and stores in keychain

**Example:**
```json
"settings": [
  {
    "name": "API_KEY",
    "description": "Your API key for the service",
    "sensitive": true
  },
  {
    "name": "DEFAULT_BRANCH",
    "description": "Default git branch name",
    "sensitive": false
  }
]
```

**Storage:** Sensitive settings stored in keychain; all settings saved to extension's `.env` file.

## Variable Substitution

Available variables for use in any string value:

| Variable | Description | Example |
|----------|-------------|---------|
| `${extensionPath}` | Full path to extension directory | `/home/user/.gemini/extensions/my-ext` |
| `${workspacePath}` | Current workspace path | `/home/user/projects/my-project` |
| `${/}` | OS-specific path separator | `/` on Unix, `\` on Windows |
| `${pathSeparator}` | Same as `${/}` | `/` on Unix, `\` on Windows |
| `${VAR_NAME}` | Environment variable value | Reads from system environment |

**Example with variables:**
```json
{
  "name": "my-extension",
  "mcpServers": {
    "server": {
      "command": "node",
      "args": ["${extensionPath}${/}server.js"],
      "cwd": "${extensionPath}",
      "env": {
        "CONFIG_PATH": "${extensionPath}${/}config.json",
        "API_KEY": "${API_KEY}"
      }
    }
  }
}
```

## Complete Example

```json
{
  "name": "code-review-assistant",
  "version": "1.2.0",
  "mcpServers": {
    "linter": {
      "command": "node",
      "args": ["${extensionPath}/mcp/linter-server.js"],
      "env": {
        "CONFIG": "${extensionPath}/config/eslint.json"
      }
    }
  },
  "contextFileName": "GEMINI.md",
  "excludeTools": [
    "run_shell_command(rm -rf)",
    "run_shell_command(sudo)"
  ],
  "settings": [
    {
      "name": "GITHUB_TOKEN",
      "description": "GitHub personal access token for PR access",
      "sensitive": true
    }
  ]
}
```
