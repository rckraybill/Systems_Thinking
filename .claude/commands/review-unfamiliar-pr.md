# Review Unfamiliar PR

## Purpose
Review a PR in a codebase you've never seen before. Understand the system first, then review with context.

## Instructions

### 1. Get PR Information
- Ask for PR URL if not provided
- Extract: repo, owner, PR number
- Use `gh pr view <number> --repo owner/repo --json title,body,files` to get PR details

### 2. Clone/Fetch Repository (if needed)
- Check if repo exists locally
- If not: `gh repo clone owner/repo ~/temp/pr-reviews/repo-name`
- If exists: `cd` to it and `git fetch origin`
- Checkout PR branch: `gh pr checkout <number>`

### 3. Understand System Context (15-20min)
Use Explore agent for quick reconnaissance:

**Architecture reconnaissance:**
- What type of system? (web app, CLI, library, service, etc.)
- What's the tech stack? (languages, frameworks, major dependencies)
- How is code organized? (monorepo, microservices, layered architecture)
- Where are the key entry points?

**Patterns & Conventions:**
- Naming conventions (files, functions, classes)
- Testing patterns (unit/integration/e2e, where do tests live)
- Error handling patterns
- Common utilities and abstractions

**Project documentation:**
- Does CLAUDE.md exist? (project-specific guidelines)
- README (setup, architecture notes)
- CONTRIBUTING.md (PR expectations)
- package.json/requirements.txt (dependencies)

### 4. Understand PR Changes
- What files changed? `gh pr diff <number>`
- What's the stated goal? (from PR description)
- What's the actual scope? (lines changed, files affected)
- Are there tests included?

### 5. Review with Context

**Does the PR fit the system?**
- Follows project conventions?
- Uses existing patterns appropriately?
- Consistent with codebase style?

**Standard code review:**
- Correctness (logic, edge cases, error handling)
- Security (input validation, auth, secrets)
- Performance (N+1, unnecessary work)
- Testing (coverage, edge cases)
- Documentation (comments, PR description)

**Red flags for unfamiliar codebases:**
- Introduces new pattern when existing one exists
- Duplicates code that's already abstracted
- Breaks conventions without justification
- Missing tests when codebase has test coverage
- Large PR without clear explanation

### 6. Output Format

```markdown
## System Context
- **Type**: [web app / CLI / library / service]
- **Stack**: [languages, frameworks]
- **Architecture**: [brief description]
- **Key Patterns**: [notable conventions observed]

## PR Overview
- **Goal**: [what PR is trying to accomplish]
- **Scope**: [X files, Y lines changed]
- **Approach**: [how it accomplishes the goal]

## Review Findings

### Critical Issues
[Must fix before merging]

### Questions for Author
[Clarifications needed]

### Suggestions
[Improvements to consider]

### Positive Notes
[What's done well]

## Recommendation
- [ ] Approve as-is
- [ ] Approve with minor suggestions
- [ ] Request changes (see Critical Issues)
- [ ] Need more context (see Questions)
```

## Usage Examples

**With PR URL:**
```
/review-unfamiliar-pr https://github.com/org/repo/pull/123
```

**Just PR number (if in repo):**
```
/review-unfamiliar-pr 123
```

## Tips
- Spend 15-20min understanding the system before reviewing
- Look for CLAUDE.md first (project-specific context)
- Compare PR changes to existing similar code
- Don't nitpick style if it matches the project
- Focus on: correctness, security, fit with existing patterns
- Be humble: you're learning the codebase too

## Philosophy
You can't review code well without understanding the system it lives in. Context first, review second.
