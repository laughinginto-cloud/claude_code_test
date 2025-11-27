# CLAUDE.md - AI Assistant Guide

**Last Updated:** 2025-11-27
**Repository:** claude_code_test
**Status:** New Repository (No codebase yet)

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflows](#development-workflows)
4. [Key Conventions](#key-conventions)
5. [Testing Strategy](#testing-strategy)
6. [Build and Deployment](#build-and-deployment)
7. [AI Assistant Guidelines](#ai-assistant-guidelines)
8. [Common Tasks](#common-tasks)

---

## Repository Overview

### Current State
This is a newly initialized Git repository with no codebase yet. This document serves as a living guide that should be updated as the project evolves.

### Purpose
*To be defined: What is this project meant to accomplish?*

### Tech Stack
*To be defined as development begins*

### Key Dependencies
*To be listed as dependencies are added*

---

## Codebase Structure

### Directory Layout
Currently empty. Recommended structure to follow as project grows:

```
/
├── src/                  # Source code
├── tests/               # Test files
├── docs/                # Documentation
├── scripts/             # Build/automation scripts
├── config/              # Configuration files
├── .github/             # GitHub workflows and templates
├── CLAUDE.md            # This file
├── README.md            # User-facing documentation
└── package.json         # Project metadata (if Node.js)
```

### Key Files and Their Purposes
*To be documented as files are created*

---

## Development Workflows

### Git Workflow

**Branch Naming Convention:**
- Feature branches: `feature/description`
- Bug fixes: `bugfix/description`
- AI assistant branches: `claude/claude-md-<session-id>`

**Commit Message Format:**
```
<type>: <subject>

<body (optional)>
```

Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`

**Example:**
```
feat: add user authentication module

Implemented JWT-based authentication with refresh tokens
```

### Pull Request Process
1. Create feature branch from main
2. Make changes with clear, atomic commits
3. Push to remote branch
4. Create PR with descriptive title and summary
5. Include test plan in PR description
6. Address review feedback
7. Squash and merge when approved

---

## Key Conventions

### Code Style
*To be defined based on project language and team preferences*

**General Principles:**
- Write self-documenting code with clear variable/function names
- Keep functions small and focused (single responsibility)
- Avoid premature optimization
- Prefer composition over inheritance
- Handle errors explicitly, don't fail silently

### File Naming
*To be defined based on project conventions*

### Documentation Standards
- All public APIs should have documentation
- Complex algorithms require inline comments explaining "why"
- Update CLAUDE.md when making significant architectural changes

---

## Testing Strategy

### Test Structure
*To be defined as testing framework is chosen*

### Running Tests
*To be documented once test commands are established*

### Coverage Requirements
*To be defined by team*

### Test Patterns
- Unit tests: Test individual functions/methods in isolation
- Integration tests: Test component interactions
- E2E tests: Test complete user workflows

---

## Build and Deployment

### Development Environment Setup
*To be documented once project dependencies are established*

### Build Commands
*To be documented once build system is in place*

### Deployment Process
*To be documented once deployment pipeline is established*

---

## AI Assistant Guidelines

### General Principles

**DO:**
- ✅ Read files before modifying them
- ✅ Understand existing patterns before adding new code
- ✅ Use TodoWrite to track multi-step tasks
- ✅ Make atomic, focused commits
- ✅ Test changes before committing
- ✅ Ask clarifying questions when requirements are ambiguous
- ✅ Follow existing code style and conventions
- ✅ Update documentation when making changes
- ✅ Check for security vulnerabilities (XSS, injection, etc.)
- ✅ Use parallel tool calls when operations are independent

**DON'T:**
- ❌ Make changes to code you haven't read
- ❌ Add unnecessary features or "improvements"
- ❌ Over-engineer solutions
- ❌ Add code comments to unchanged code
- ❌ Create abstractions for one-time operations
- ❌ Skip error handling at system boundaries
- ❌ Commit secrets or credentials
- ❌ Use backwards-compatibility hacks for new code
- ❌ Push directly to main/master branch

### Decision-Making Framework

When implementing a feature:
1. **Understand the requirement:** Read related code and ask clarifying questions
2. **Find similar patterns:** Search codebase for existing implementations
3. **Plan the approach:** Use TodoWrite for complex tasks
4. **Implement minimally:** Only add what's necessary
5. **Test thoroughly:** Verify the change works as expected
6. **Document if needed:** Update docs for public APIs or complex logic

### Security Considerations
- Validate all user input at system boundaries
- Use parameterized queries to prevent SQL injection
- Sanitize output to prevent XSS attacks
- Never log or commit sensitive data (passwords, API keys, tokens)
- Use secure random number generation for security-critical operations
- Keep dependencies updated to patch known vulnerabilities

### Performance Considerations
- Don't optimize prematurely
- Profile before optimizing
- Consider Big O complexity for data structure choices
- Cache expensive operations when appropriate
- Use lazy loading for large datasets

---

## Common Tasks

### Starting a New Feature
```bash
# Create and switch to feature branch
git checkout -b feature/my-feature

# Make changes, test, commit
git add .
git commit -m "feat: implement my feature"

# Push to remote
git push -u origin feature/my-feature
```

### Running Tests
*To be documented*

### Building the Project
*To be documented*

### Debugging Common Issues
*To be documented as common issues are discovered*

---

## Project-Specific Notes

### Architecture Decisions
*To be documented as architectural choices are made*

### Known Issues and Limitations
*To be documented as issues are discovered*

### Future Improvements
*To be documented as ideas emerge*

---

## Updating This Document

This document should be updated whenever:
- Major architectural changes are made
- New conventions are established
- Build/test/deployment processes change
- Common issues and their solutions are discovered
- New patterns or best practices are adopted

**How to Update:**
1. Make changes to CLAUDE.md
2. Commit with message: `docs: update CLAUDE.md`
3. Include in your PR if part of a larger change

---

## Resources

### Documentation Links
*To be added as project documentation is created*

### External Resources
- [Conventional Commits](https://www.conventionalcommits.org/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Git Best Practices](https://git-scm.com/book/en/v2)

---

**Note to AI Assistants:** This document is your primary reference for understanding this codebase. Always consult it before making changes. If you find it outdated, please update it as part of your work.
