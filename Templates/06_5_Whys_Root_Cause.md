---
type: Template
domain: Problem Discovery & Framing
pattern: Root cause analysis, retrospectives, incident investigation
framework: 5 Whys (Toyota Production System)
tags: #template #root-cause #retrospective
---

# 5 Whys Root Cause Analysis Template

## When to Use This Template

- ✅ Incident postmortem or retrospective
- ✅ Recurring problem that needs root cause understanding
- ✅ Want to drill from symptom to underlying cause
- ✅ Simple, lightweight root cause analysis (not complex systems)
- ✅ Team wants shared understanding of "why" something happened

## Prerequisites

- Clear starting problem or incident
- Participants who understand the system
- Blameless culture (focus on system, not individuals)

---

## Template

### Step 1: Define the Problem

**Goal**: Start with clear, observable problem statement

**Fill in**:

- **Problem Statement**: [What happened? Observable symptom.]
  -

- **When**: [Date/time of incident or first observation]
  -

- **Impact**: [Who/what was affected? Severity?]
  -

- **Context**: [Relevant background or conditions]
  -

---

### Step 2: Ask "Why?" Five Times

**Goal**: Drill from symptom to root cause

**Instructions**:
- Start with the problem
- Ask "why did this happen?" → Answer
- Ask "why did THAT happen?" → Answer
- Repeat until you reach root cause (often ~5 iterations)
- Stop when further "why" doesn't yield actionable insight

---

#### Problem: [Restate from Step 1]

-

**Why #1**: Why did this problem occur?
- **Answer**:

**Why #2**: Why did [answer from Why #1] happen?
- **Answer**:

**Why #3**: Why did [answer from Why #2] happen?
- **Answer**:

**Why #4**: Why did [answer from Why #3] happen?
- **Answer**:

**Why #5**: Why did [answer from Why #4] happen?
- **Answer**:

(Continue if needed, or stop if you've reached root cause)

---

### Step 3: Identify Root Cause

**Goal**: Converge on the underlying system issue

**Fill in**:

- **Root Cause**: [Deepest "why" that is actionable]
  -

- **How do you know this is the root cause?**
  - [Evidence or reasoning]

- **Is this root cause actionable?** [Can you fix this, or is it too abstract?]
  - ✅ Actionable / ❌ Too abstract (need to go deeper or different angle)

---

### Step 4: Contributing Factors

**Goal**: Recognize that root cause is rarely singular

**Fill in**:

Beyond the root cause, what else contributed?

- **Contributing Factor 1**:
  -

- **Contributing Factor 2**:
  -

- **Contributing Factor 3**:
  -

---

### Step 5: Preventive Actions

**Goal**: Identify fixes to prevent recurrence

**Fill in**:

For the root cause:
- **Action**: [What to change/fix]
  -
- **Owner**:
- **Due Date**:
- **Success Measure**: [How to verify it worked]

For contributing factors:
- **Action 1**:
  - Owner:
  - Due:

- **Action 2**:
  - Owner:
  - Due:

---

### Step 6: Validation

**Goal**: Ensure analysis is sound and actionable

**Validation Questions**:
- [ ] If we fix the root cause, will the problem not recur?
- [ ] Is the root cause specific enough to act on?
- [ ] Did we avoid blame (focused on system, not individuals)?
- [ ] Are action items assigned with owners and dates?
- [ ] Did we consider contributing factors beyond single root cause?

---

## Success Criteria

- [ ] Root cause identified and actionable
- [ ] Contributing factors recognized
- [ ] Preventive actions defined with owners
- [ ] Team has shared understanding of "why"
- [ ] Actions will prevent recurrence (not just symptoms)
- [ ] Blameless (focused on system improvement)

---

## Common Pitfalls

- 🔴 **Stopping too early**: "Human error" is rarely the root cause (why was error possible?)
- 🔴 **Going too deep**: Sometimes 3 whys is enough, don't force 5 if not meaningful
- 🔴 **Blame**: "Bob messed up" is not a root cause (why was Bob able to mess up?)
- 🔴 **Oversimplification**: Complex systems often have multiple causes, not one root cause
- 🔴 **Unactionable root cause**: "Market dynamics" - too abstract to fix
- 🔴 **Not following through**: Actions identified but never implemented

---

## Worked Example

### Problem: Production outage, 2 hours downtime, affected all users

**Why #1**: Why did production go down?
- **Answer**: Database ran out of disk space

**Why #2**: Why did database run out of disk space?
- **Answer**: Logs weren't being rotated, filled up disk

**Why #3**: Why weren't logs being rotated?
- **Answer**: Log rotation cron job was disabled during maintenance and never re-enabled

**Why #4**: Why wasn't log rotation job re-enabled?
- **Answer**: No checklist for post-maintenance tasks, relied on memory

**Why #5**: Why is there no checklist?
- **Answer**: We haven't documented operational procedures

**Root Cause**: Lack of documented operational procedures → no post-maintenance checklist → log rotation disabled and forgotten

**Contributing Factors**:
- No disk space monitoring alerts
- Single point of failure (one database)
- No runbook for maintenance tasks

**Preventive Actions**:
1. Create post-maintenance checklist (Owner: DevOps, Due: Next week)
2. Add disk space alerts (Owner: SRE, Due: This week)
3. Document common operational procedures (Owner: Team, Due: Next month)

**Validation**:
- ✅ If we have checklist, logs will be rotated after maintenance
- ✅ Root cause is specific and actionable
- ✅ Analysis was blameless (didn't blame person who did maintenance)

---

## When 5 Whys Isn't Enough

**Use a different technique when**:
- System is complex with many interacting factors → Use Fishbone Diagram
- Multiple root causes likely → Use Fault Tree Analysis
- Need to explore many branches → Use Systems Thinking / Causal Loops
- Simple problem with obvious cause → Don't over-analyze, just fix it

**5 Whys works best for**:
- Linear causation (A caused B caused C...)
- Moderate complexity
- When you want quick, lightweight analysis
- Team retrospectives and learning

---

## Related

- **Frameworks**: Fishbone Diagram, Fault Tree Analysis, Hypothesis-Driven Debugging
- **IMs**: [[Root Cause Patterns]], [[Blameless Postmortems]]
- **Other Templates**: [[Hypothesis-Driven Debugging]], [[Problem Statement Canvas]]

---

*Remember: 5 Whys is a tool for understanding, not blame. Focus on system improvements. If you find yourself saying "Bob messed up," ask "Why was Bob able to mess up?" to find the system issue.*
