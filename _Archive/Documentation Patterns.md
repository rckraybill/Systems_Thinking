
## Ideas to try
- diataxis per folder.
-  Categorizing what I already have



That's totally valid feedback! Diátaxis can feel forced and artificial, especially for technical systems documentation. Let me help you think through alternatives.

## What's Not Working with Diátaxis?

Before we pivot, what specifically feels wrong? (Helps me suggest better alternatives):

- **Too rigid?** Hard to categorize docs that blend tutorial + reference + how-to?
- **Duplication pressure?** Same info needs to live in multiple categories?
- **Hard to navigate?** Users don't think "I need a tutorial" - they think "I need to investigate a bug"?
- **Doesn't match mental model?** Engineers think in systems/tasks, not document types?
- **Too much overhead?** Maintaining 4 separate category folders is complex?

---

## Alternative Organization Patterns

### 1. **System-Centric** (Most Common for Technical Docs)

```
_Reference/
├── Analytics_API/
│   ├── Overview.md                    ← What it is, architecture
│   ├── Getting_Started.md             ← Quick start, run locally
│   ├── Investigation_Toolkit.md       ← Tools you can use
│   ├── Common_Workflows.md            ← Step-by-step guides
│   ├── API_Reference.md               ← Schema, endpoints
│   ├── Troubleshooting.md             ← Common issues
│   └── Investigations/                ← Past investigations as examples
│       └── 41_Engagement_Score/
├── LumenX/
│   ├── Overview.md
│   ├── Getting_Started.md
│   └── ...
└── VideoCloud/
    └── ...
```

**Pros**: Natural navigation, all info about a system in one place
**Cons**: Some cross-cutting concerns (like "investigation patterns") repeat

---

### 2. **Task-Centric** (What Are You Trying to Do?)

```
_Reference/
├── Investigating_Discrepancies/
│   ├── Overview.md                    ← When to use, general approach
│   ├── Analytics_API_Discrepancies.md ← System-specific
│   ├── LumenX_Pipeline_Issues.md
│   └── Tools_and_Queries.md           ← BigQuery queries, bq CLI, etc.
├── Adding_New_Features/
│   ├── Adding_New_Superset.md
│   ├── Adding_New_Field.md
│   └── ...
├── Debugging_Production/
│   ├── Logs_and_Monitoring.md
│   ├── Common_Issues.md
│   └── ...
└── Systems_Reference/                 ← Pure lookup info
    ├── Analytics_API/
    ├── LumenX/
    └── ...
```

**Pros**: Matches how people actually work (goal-oriented)
**Cons**: Same system info scattered across multiple task folders

---

### 3. **Hybrid: System + Context** (Best of Both?)

```
_Reference/
├── Analytics_API/
│   ├── README.md                      ← Start here
│   ├── Setup_and_Running.md
│   ├── Code_Structure.md
│   ├── For_Investigators.md           ← Context: investigating bugs
│   ├── For_Developers.md              ← Context: adding features
│   ├── API_Schema.md                  ← Pure reference
│   └── Past_Investigations/
├── LumenX/
│   ├── README.md
│   ├── For_Pipeline_Developers.md
│   ├── For_Data_Analysts.md
│   └── ...
└── Cross_Cutting/                     ← Things that span systems
    ├── BigQuery_Investigation_Patterns.md
    ├── Git_Workflow.md
    └── ...
```

**Pros**: System-centric but contextual within
**Cons**: Still need to figure out contexts

---

### 4. **The "README-First" Pattern** (Lightweight)

```
_Reference/
├── Analytics_API/
│   └── README.md                      ← Everything important in ONE file
│       ├── What is it?
│       ├── Quick start (run locally)
│       ├── Investigation toolkit
│       ├── Common workflows
│       ├── API reference
│       ├── Troubleshooting
│       └── Links to detailed docs only if needed
├── LumenX/
│   └── README.md
└── ...
```

**Pros**: Dead simple, one file per system
**Cons**: Files can get huge, harder to maintain

---

### 5. **The "Start Here" Pattern** (Navigation-First)

```
_Reference/
├── START_HERE.md                      ← "What do you want to do?"
│   ├── Investigate a discrepancy → Analytics_API/Investigations.md
│   ├── Add a new field → LumenX/Adding_Fields.md
│   ├── Understand architecture → {System}/Architecture.md
│   └── Look up API → {System}/API_Reference.md
│
├── Analytics_API/
│   ├── Investigations.md              ← All investigation info
│   ├── Development.md                 ← All development info
│   ├── Architecture.md
│   └── API_Reference.md
└── ...
```

**Pros**: Clear entry point, goal-oriented navigation
**Cons**: Still need good internal organization

---

## My Recommendation

For RNA specifically, I'd suggest **System-Centric with Context Sections**:

```
_Reference/
├── Analytics_API/
│   ├── 00_README.md                   ← Start here, quick nav
│   ├── 01_Architecture.md             ← Understanding
│   ├── 02_Setup.md                    ← Getting started
│   ├── 03_Investigation_Toolkit.md    ← What you can do
│   ├── 04_Common_Workflows.md         ← How to do common tasks
│   ├── 05_API_Reference.md            ← Lookup
│   └── Investigations/                ← Examples to learn from
│       └── 41_Engagement_Score/
```

**Why this works**:
- Natural: All Analytics API info together
- Numbered: Suggests a reading order but not required
- Flexible: Can add/remove sections as needed
- Practical: Past investigations as learning examples

---

## What Do You Think?

Which pattern resonates with you? Or describe what you'd LIKE to see when you open `_Reference/Analytics_API/` - what structure would be most helpful?