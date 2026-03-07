---
type: Template
domain: Writing & Communication
pattern: Writing proposals, documentation, technical memos
framework: Pyramid Principle + SCQA
tags: #template #writing #communication
---

# Technical Writing Template (Pyramid + SCQA)

## When to Use This Template

- ✅ Writing technical proposal for executives
- ✅ Architecture decision document
- ✅ Project status memo or report
- ✅ Technical documentation for non-technical audience
- ✅ Need to persuade or inform with clarity

## Prerequisites

- Clear objective for the document (inform, persuade, decide?)
- Understanding of audience (technical level, priorities)
- Key message or recommendation defined

---

## Template

### Step 1: Audience Analysis

**Goal**: Tailor message to reader's needs

**Fill in**:

- **Primary audience**: [Who will read this?]
  -

- **Technical expertise**: [Novice / Intermediate / Expert]
  -

- **What they care about**: [Speed / Cost / Quality / Risk / Innovation]
  -

- **Decision role**: [Advisor / Decider / Executor / Observer]
  -

- **Attention span**: [Executive summary only / Full report / Technical deep-dive]
  -

- **Action needed**: [What should they do after reading?]
  -

---

### Step 2: SCQA Framework (Hook Structure)

**Goal**: Hook reader with context → problem → question → answer

#### S - Situation (Set the Scene)
**What's the current state? Background context.**

-

#### C - Complication (Introduce the Problem)
**What changed? What's wrong? What tension exists?**

-

#### Q - Question (Pose the Key Question)
**What question does this raise? What should we do?**

-

#### A - Answer (Your Recommendation/Conclusion)
**Bottom line up front. What's your answer?**

-

---

### Step 3: Pyramid Structure (Outline)

**Goal**: Answer first, then supporting arguments (top-down, not bottom-up)

```
Answer/Conclusion
├─ Key Argument 1
│  ├─ Supporting Point A
│  └─ Supporting Point B
├─ Key Argument 2
│  ├─ Supporting Point C
│  └─ Supporting Point D
└─ Key Argument 3
   ├─ Supporting Point E
   └─ Supporting Point F
```

**Fill in**:

**Answer/Conclusion**: [Restate from SCQA]
-

**Key Argument 1**: [First reason supporting your conclusion]
-
  - Supporting Point A:
  - Supporting Point B:

**Key Argument 2**: [Second reason]
-
  - Supporting Point C:
  - Supporting Point D:

**Key Argument 3**: [Third reason]
-
  - Supporting Point E:
  - Supporting Point F:

---

### Step 4: Translation Layers (Audience-Specific)

**Goal**: Adapt detail level to audience

#### Executive Layer (Why + Impact)
**1-2 sentences. Business value, costs, risks, timeline.**

-

#### Manager Layer (What + How Overview)
**1 paragraph. Approach, alternatives considered, resource needs.**

-

#### Technical Layer (Implementation Details)
**Multiple paragraphs. Architecture, code, APIs, tradeoffs. Include only if audience needs this.**

-

---

### Step 5: Document Structure

**Goal**: Progressive disclosure - high-level first, detail later

#### Executive Summary (Standalone)
**1 page max. Can be read independently. Includes SCQA and recommendation.**

-

#### Context & Motivation (Why This Matters)
**Background, business drivers, problem statement.**

-

#### Recommendation / Conclusion (What to Do)
**Clear, actionable recommendation. Restate from exec summary.**

-

#### Supporting Arguments (Why This Recommendation)
**Use pyramid structure. Each key argument gets a section.**

Section 1: [Key Argument 1]
-

Section 2: [Key Argument 2]
-

Section 3: [Key Argument 3]
-

#### Alternatives Considered (What Else Was Evaluated)
**Briefly cover why other options were rejected.**

-

#### Risks & Mitigations (What Could Go Wrong)
**Be transparent about downsides and how to address them.**

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| [Risk 1] | [H/M/L] | [H/M/L] | [How to address] |
| [Risk 2] | | | |

#### Next Steps (What Happens Now)
**Clear action items with owners and timelines.**

- [ ] [Action 1] - Owner: ___ - Due: ___
- [ ] [Action 2] - Owner: ___ - Due: ___

#### Appendix (Deep Technical Details)
**Raw data, code samples, detailed analysis. Optional, for those who want depth.**

-

---

## Success Criteria

- [ ] Executive summary is standalone (reader could stop there)
- [ ] Conclusion comes first (not buried at end)
- [ ] Arguments are logical and well-supported
- [ ] Scannable (headers, bullets, not wall of text)
- [ ] Reader can take action after reading
- [ ] Alternatives addressed (not just promoting one option)
- [ ] Risks stated transparently

---

## Common Pitfalls

- 🔴 **Burying the lede**: Conclusion at end (readers might not get there)
- 🔴 **Wrong audience level**: Too technical for executives, too vague for engineers
- 🔴 **Wall of text**: No headers, bullets, or visual breaks
- 🔴 **No clear action**: Reader doesn't know what to do next
- 🔴 **Ignoring alternatives**: Only presenting preferred option
- 🔴 **Hiding risks**: Pretending downsides don't exist
- 🔴 **Too long**: Document that should be 2 pages is 20

---

## Worked Example

**Scenario**: Proposal to migrate from monolith to microservices

### Audience: Engineering VP (technical, cares about risk and timeline)

### SCQA:
- **S**: We run monolithic Rails app serving 10M users
- **C**: Deployment takes 2 hours, frequent outages, team velocity declining
- **Q**: How do we improve deployment speed and reliability?
- **A**: Migrate to microservices over 12 months, starting with highest-risk components

### Pyramid Structure:
- **Answer**: Adopt microservices architecture
  - **Arg 1**: Reduces deployment risk (deploy services independently)
    - Point A: Monolith outage affects all users
    - Point B: Service isolation limits blast radius
  - **Arg 2**: Improves team velocity (teams own services end-to-end)
    - Point C: Currently blocked on monolith deploy queue
    - Point D: Services enable parallel development
  - **Arg 3**: Proven approach at similar scale (Netflix, Amazon, etc.)

### Translation Layers:
- **Executive**: "Microservices will reduce outages by 60% and speed up feature delivery by 3x, at cost of $2M over 12 months."
- **Manager**: "Migrate 15 services over 12 months, starting with auth service (highest impact). Need 3 additional engineers."
- **Technical**: "Use Kubernetes on GKE, gRPC for inter-service communication, Istio service mesh..."

### Document:
**Exec Summary**: We should migrate to microservices to reduce deployment risk and improve velocity. Start with auth service (Q1), complete in 12 months. Cost: $2M, benefit: 60% fewer outages, 3x faster delivery.

**Sections**:
1. Why Now (Context)
2. Recommendation (Microservices)
3. Supporting Arguments (Risk, Velocity, Proven)
4. Alternatives (Keep monolith, serverless) - why rejected
5. Risks (Complexity, cost) - how to mitigate
6. Next Steps (RFC → pilot → rollout)

---

## Related

- **Frameworks**: Progressive Disclosure, Audience Mapping, Hero's Journey
- **IMs**: [[Technical Storytelling]], [[Communication Patterns]]
- **Other Templates**: [[Problem Statement Canvas]], [[Multi-Criteria Decision Analysis]]

---

*Remember: Readers are busy. Give them the answer first, then let them dive deeper if interested. Respect their time by being concise and scannable.*
