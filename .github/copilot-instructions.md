# Project-Specific Copilot Instructions

This file contains instructions specific to this repository. Place project guidelines, coding standards, and architectural decisions here.

---

## Code Style

- Use the language's standard formatter (Prettier for JS/TS, Black for Python, Google Style for Java)
- Max line length: 100 characters
- Indent: 2 spaces for JavaScript/YAML, 4 spaces for Python/Java

## Testing Requirements

- Minimum 80% code coverage
- All public APIs must have tests
- Use descriptive test names
- Group related tests

## Commit Messages

Follow Conventional Commits:
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation
- `test:` - Test-related changes
- `refactor:` - Code refactoring
- `perf:` - Performance improvements
- `chore:` - Maintenance tasks

Example:
```
feat: add user authentication endpoint

- Implement JWT-based authentication
- Add password hashing with bcrypt
- Include refresh token rotation
- Add comprehensive tests
```

## Security

- Never commit secrets, API keys, or credentials
- Use environment variables for sensitive data
- Keep dependencies up to date
- Run security audits regularly

## Documentation

- Every public function/class must be documented
- Include usage examples
- Document error cases
- Update README when adding features

## PR Requirements

Before creating a PR:
1. Run all tests locally
2. Check code coverage
3. Run linter
4. Update documentation
5. Review your own changes

