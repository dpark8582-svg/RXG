# CLAUDE.md — AI Assistant Guide for RXG

This file provides guidance for AI assistants (Claude, Copilot, etc.) working in this repository.

---

## Repository Overview

**Project:** RXG
**Remote:** `dpark8582-svg/RXG`
**Current State:** Initial repository setup — no source files exist yet.

This document will be updated as the project grows. The conventions and workflows below establish the baseline for future development.

---

## Git Workflow

### Branch Naming

- Feature branches: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- Documentation: `docs/<short-description>`
- Claude-generated branches: `claude/<description>-<session-id>`

### Commit Messages

Use clear, imperative-style commit messages:

```
Add user authentication module
Fix null pointer in payment handler
Update CLAUDE.md with new conventions
```

- First line: 50 characters or fewer, imperative mood
- Leave a blank line before the body if additional detail is needed
- Reference issue numbers where applicable: `Fixes #42`

### Push Protocol

Always push with tracking:

```bash
git push -u origin <branch-name>
```

Never force-push to `main`/`master` without explicit permission.

---

## Development Conventions

### Code Style

To be defined as the project's technology stack is established. Update this section when:
- A primary language is chosen (add linter/formatter config)
- A framework is adopted (add framework-specific conventions)
- A test suite is configured (add test commands here)

### File Organization

To be documented once the project structure is established. Common patterns to follow:
- Group related files by feature/domain, not by type
- Keep configuration at the project root
- Place tests adjacent to the code they test, or in a top-level `tests/` directory

---

## Working with AI Assistants

### Key Principles

1. **Read before editing.** Always read a file before modifying it to understand existing patterns.
2. **Minimal changes.** Only make changes directly requested or clearly necessary — avoid scope creep.
3. **No speculative features.** Do not add error handling, fallbacks, or abstractions for hypothetical scenarios.
4. **No unnecessary files.** Do not create new files unless absolutely required; prefer editing existing ones.
5. **Security first.** Never introduce SQL injection, XSS, command injection, or other OWASP Top 10 vulnerabilities.

### Confirming Risky Actions

Before performing any of these, confirm with the user:
- Deleting files or directories
- Force-pushing or resetting git history
- Dropping databases or truncating tables
- Modifying CI/CD pipelines or shared infrastructure

### Branch Requirements

All Claude-initiated work should be on a branch prefixed with `claude/` and suffixed with the session ID (e.g., `claude/add-feature-oQSYJ`). Never push to `main` directly.

---

## Testing

### Running Tests

*To be filled in once a test suite is configured.*

```bash
# Example — update when a test framework is chosen:
# npm test
# pytest
# go test ./...
# bundle exec rspec
```

### Test Conventions

- All new features should include tests
- Bug fixes should include a regression test
- Tests must pass before merging to `main`

---

## Build & Deployment

*To be documented once build tooling is established.*

---

## Environment Setup

*To be documented once dependencies and tooling are established.*

Common things to document here:
- Required environment variables (never commit secrets)
- How to install dependencies
- How to start the development server
- Any required external services

---

## Project-Specific Notes

*This section is intentionally blank — update it as important architectural decisions, gotchas, or domain knowledge emerge during development.*

---

*Last updated: 2026-03-06. Keep this file current as the project evolves.*
