---
name: Code Review Guidelines
description: This skill should be used when the user asks to "review code", "check code quality", or "analyze for bugs".
version: 1.0.0
---

# Code Review Guidelines

When performing code reviews, follow these principles.

## Quality Checklist

1. **Readability**: Is the code easy to understand?
2. **Maintainability**: Can this code be easily modified?
3. **Correctness**: Does it handle edge cases?
4. **Security**: Are there any vulnerabilities?

## Common Issues

### Code Smells
- Long functions (>50 lines)
- Deep nesting (>3 levels)
- Magic numbers
- Duplicated code

### Security Concerns
- SQL injection
- XSS vulnerabilities
- Hardcoded credentials
- Insecure dependencies
