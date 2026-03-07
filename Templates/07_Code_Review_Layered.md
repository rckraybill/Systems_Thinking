---
type: Template
domain: Code Review & QA
pattern: PR review, quality assessment, design review
framework: Layered Review (Correctness → Performance → Maintainability → Security)
tags: #template #code-review #quality
---

# Code Review (Layered) Template

## When to Use This Template

- ✅ Reviewing pull request or code changes
- ✅ Architecture or design review
- ✅ Quality assessment of unfamiliar code
- ✅ Need systematic review (not just "looks good")
- ✅ Want to ensure multiple quality dimensions covered

## Prerequisites

- Access to code changes (diff, PR, branch)
- Understanding of context (what problem does this solve?)
- Ability to test or run code locally (if needed)

---

## Template

### Step 0: Context & Scope

**Goal**: Understand what's being reviewed and why

**Fill in**:

- **What's being changed**: [Feature, bugfix, refactor, etc.]
  -

- **Why this change**: [Problem it solves, ticket reference]
  -

- **Scope**: [How many files, lines changed]
  -

- **Risk level**: [Low / Medium / High]
  -

---

## Layer 1: Correctness

**Goal**: Does it do what it's supposed to? Is the logic right?

### Functional Correctness
- [ ] **Does it solve the stated problem?**
  - ✅ Yes / ❌ No / ⚠️ Partially
  - Notes:

- [ ] **Is the business logic correct?**
  - ✅ Yes / ❌ No / ⚠️ Uncertain
  - Notes:

### Edge Cases
- [ ] **Are edge cases handled?**
  - Empty inputs
  - Null/undefined values
  - Boundary conditions (0, max, negative numbers)
  - Notes:

### Error Handling
- [ ] **Are errors handled appropriately?**
  - Try/catch blocks present
  - Errors logged or surfaced
  - Graceful degradation
  - Notes:

### Tests
- [ ] **Are tests present?**
  - ✅ Unit tests / ✅ Integration tests / ❌ No tests
  - Notes:

- [ ] **Do tests cover key scenarios?**
  - Happy path
  - Error cases
  - Edge cases
  - Notes:

- [ ] **Do tests pass?**
  - ✅ All passing / ❌ Failing / ⚠️ Didn't run
  - Notes:

**Layer 1 Summary**:
- **Correctness Rating**: [High / Medium / Low confidence]
- **Blockers**: [Must-fix issues]
  -

---

## Layer 2: Performance

**Goal**: Is it efficient? Will it scale?

### Algorithmic Complexity
- [ ] **Is algorithm complexity appropriate?**
  - Current: O(?)
  - Acceptable for use case: ✅ Yes / ❌ No
  - Notes:

### Resource Usage
- [ ] **Memory usage reasonable?**
  - Potential memory leaks
  - Large allocations
  - Notes:

- [ ] **I/O operations efficient?**
  - Database queries (N+1 problem?)
  - API calls (batching possible?)
  - File operations
  - Notes:

### Bottlenecks
- [ ] **Are there obvious bottlenecks?**
  - Loops doing expensive operations
  - Synchronous where async would help
  - Unnecessary repeated work
  - Notes:

### Performance Tests
- [ ] **Has performance been validated?**
  - Benchmarks run
  - Load testing
  - Profiling data
  - Notes:

**Layer 2 Summary**:
- **Performance Rating**: [Optimal / Acceptable / Concerning / Problematic]
- **Recommendations**:
  -

---

## Layer 3: Maintainability

**Goal**: Is it readable? Can others work with this code?

### Readability
- [ ] **Is code easy to understand?**
  - Clear naming (variables, functions, classes)
  - Appropriate comments (why, not what)
  - Consistent style
  - Notes:

### Modularity
- [ ] **Is code well-organized?**
  - Single Responsibility Principle
  - DRY (Don't Repeat Yourself)
  - Appropriate abstraction level
  - Notes:

### Code Smells
**Check for common smells**:
- [ ] Duplicated code
- [ ] Long methods/functions (>50 lines?)
- [ ] Large classes (too many responsibilities)
- [ ] Feature envy (method uses another class's data more than its own)
- [ ] Magic numbers (unexplained constants)
- [ ] Deep nesting (>3 levels)
- [ ] God objects (knows/does too much)

**Detected Smells**:
-

### Testability
- [ ] **Is code testable?**
  - Pure functions where possible
  - Dependencies injectable
  - Not tightly coupled
  - Notes:

### Documentation
- [ ] **Is documentation adequate?**
  - Public API documented
  - Complex logic explained
  - Examples provided (if needed)
  - Notes:

**Layer 3 Summary**:
- **Maintainability Rating**: [Excellent / Good / Needs Work / Poor]
- **Refactoring Suggestions**:
  -

---

## Layer 4: Security

**Goal**: Are there security vulnerabilities?

### Input Validation
- [ ] **Is user input validated?**
  - Type checking
  - Range checking
  - Format validation
  - Notes:

### Injection Vulnerabilities
- [ ] **Are injection attacks prevented?**
  - SQL injection (parameterized queries?)
  - XSS (output escaping?)
  - Command injection
  - Notes:

### Authentication & Authorization
- [ ] **Are auth checks present where needed?**
  - User authenticated
  - User authorized for this action
  - Notes:

### Secrets Management
- [ ] **Are secrets handled properly?**
  - No hardcoded passwords/keys
  - Credentials from secure storage
  - Notes:

### Data Exposure
- [ ] **Is sensitive data protected?**
  - PII not logged
  - Passwords hashed
  - Encryption where needed
  - Notes:

### Dependencies
- [ ] **Are dependencies secure?**
  - No known vulnerabilities (check CVEs)
  - Dependencies up to date
  - Notes:

**Layer 4 Summary**:
- **Security Rating**: [Secure / Minor Issues / Concerning / Critical]
- **Security Issues**:
  -

---

## Cross-Cutting Concerns (CCCs)

### Reliability
- [ ] Fault tolerance (handles failures gracefully)
- [ ] Retry logic (where appropriate)
- [ ] Circuit breakers (if calling external services)
- Notes:

### Observability
- [ ] Logging (appropriate level and content)
- [ ] Metrics (if relevant)
- [ ] Tracing (if distributed system)
- Notes:

### Cost
- [ ] Resource efficiency (CPU, memory, storage, network)
- [ ] Scalability (cost implications at scale)
- Notes:

---

## Overall Assessment

### Summary
- **Correctness**: [Rating]
- **Performance**: [Rating]
- **Maintainability**: [Rating]
- **Security**: [Rating]

### Recommendation
- [ ] ✅ **Approve** - Ready to merge
- [ ] ⚠️ **Approve with Comments** - Can merge, but suggest improvements
- [ ] 🔄 **Request Changes** - Must fix before merge
- [ ] ❌ **Reject** - Fundamental issues, start over

### Blockers (Must Fix Before Merge)
1.
2.
3.

### Suggestions (Nice to Have)
1.
2.
3.

### Praise (What Went Well)
1.
2.
3.

---

## Success Criteria

- [ ] All four layers reviewed (correctness, performance, maintainability, security)
- [ ] Tests pass (if tests exist)
- [ ] No critical security issues
- [ ] Code is understandable
- [ ] Feedback is constructive and actionable
- [ ] Reviewer understands the change

---

## Common Pitfalls

- 🔴 **Nitpicking style**: Focus on substance, not just formatting
- 🔴 **Skipping layers**: Reviewing correctness but ignoring security
- 🔴 **Not running code**: Assuming it works without testing
- 🔴 **Vague feedback**: "This doesn't look right" (be specific!)
- 🔴 **Not checking tests**: Assuming tests are good without reviewing them
- 🔴 **Only finding problems**: Also acknowledge what's good

---

## Worked Example

**Change**: Add user registration endpoint

### Layer 1 - Correctness: ✅ Good
- Logic creates user, sends welcome email
- Edge case: duplicate email handled (returns 409)
- Tests: Unit tests present and passing

### Layer 2 - Performance: ⚠️ Minor Issue
- Email sending is synchronous (blocks response)
- Suggestion: Move to background job

### Layer 3 - Maintainability: ✅ Good
- Code is clear, well-named
- Appropriate comments
- No code smells detected

### Layer 4 - Security: 🔄 Must Fix
- **BLOCKER**: Password not hashed (stored in plaintext!)
- Input validation good (email format checked)
- Auth not needed (public endpoint for registration)

### Recommendation: 🔄 Request Changes
**Blockers**:
1. Hash password before storing (use bcrypt)

**Suggestions**:
1. Consider async email sending (background job)

**Praise**:
1. Good test coverage
2. Clean, readable code

---

## Related

- **Frameworks**: Code Smells (Martin Fowler), SOLID Principles, Security Best Practices
- **IMs**: [[Code Review Patterns]], [[Security Checklist]]
- **Other Templates**: [[Hypothesis-Driven Debugging]], [[5 Whys Root Cause]]

---

*Remember: Code review is about shared learning and quality, not gatekeeping. Be kind, be specific, acknowledge good work, and focus on the code (not the person).*
