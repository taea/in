# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

## Repository Overview

This is a newly initialized repository with no existing source code. This CLAUDE.md serves as the foundational documentation to be updated as the project evolves.

**Remote**: `http://local_proxy@127.0.0.1:37103/git/taea/in`
**Repository**: `taea/in`

---

## Git Workflow

### Branch Naming Conventions

- Feature/AI branches: `claude/<description>-<session-id>` (e.g., `claude/add-claude-documentation-ZVgER`)
- Follow whatever naming convention is established as the project grows

### Commit Practices

- Write clear, descriptive commit messages in the imperative mood (e.g., "Add user authentication", not "Added user authentication")
- Keep commits focused and atomic — one logical change per commit
- Reference issue numbers when applicable (e.g., `Fix login bug (#42)`)

### Push Workflow

```bash
git push -u origin <branch-name>
```

- Always push to the designated feature branch, never directly to main/master without review
- AI assistant branches must follow the `claude/` prefix convention

---

## Development Setup

> This section should be updated once a technology stack and project structure are established.

### Prerequisites

_To be documented once the stack is chosen._

### Installation

```bash
# Clone the repository
git clone http://local_proxy@127.0.0.1:37103/git/taea/in
cd in

# Install dependencies (update command based on stack)
# npm install        # Node.js
# pip install -r requirements.txt   # Python
# cargo build        # Rust
# go mod download    # Go
```

### Running the Project

_To be documented._

### Running Tests

_To be documented._

---

## Project Structure

> Update this section as files and directories are added.

```
in/
├── CLAUDE.md          # This file — AI assistant guidance
└── (project files to be added)
```

---

## Code Conventions

> These are defaults to follow until project-specific conventions are established.

### General

- Prefer clarity over cleverness
- Keep functions small and focused on a single responsibility
- Avoid over-engineering — implement only what is currently needed
- Do not add comments for self-evident code; comment only non-obvious logic

### Error Handling

- Handle errors explicitly; do not silently swallow them
- Only validate at system boundaries (user input, external APIs)
- Trust internal code and framework guarantees

### Security

- Never commit secrets, API keys, or credentials — use environment variables
- Validate all external input at system boundaries
- Follow OWASP Top 10 guidelines when writing web-facing code

---

## AI Assistant Guidelines

When working in this repository, AI assistants should:

1. **Read before editing** — Always read a file before modifying it
2. **Minimize scope** — Only make changes directly requested or clearly necessary
3. **No unsolicited improvements** — Do not refactor, add docstrings, or clean up code beyond the task
4. **No speculative features** — Do not add configurability, fallbacks, or handlers for scenarios that don't exist yet
5. **Prefer editing over creating** — Modify existing files rather than creating new ones when possible
6. **Atomic commits** — Commit logically grouped changes with clear messages
7. **Use the right branch** — Always develop on the designated `claude/` branch; push only to that branch

### Sensitive Operations

Always confirm with the user before:
- Deleting files or directories
- Force-pushing or resetting branches
- Modifying CI/CD pipelines
- Any action that is hard to reverse

---

## Environment Variables

> Document required environment variables here as they are introduced.

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| _None yet_ | — | — | — |

---

## CI/CD

> Document the CI/CD pipeline here once it is configured.

_To be documented._

---

## Contributing

1. Create a branch from the latest main/master
2. Make your changes following the conventions above
3. Ensure all tests pass before pushing
4. Open a pull request with a clear description of the changes
