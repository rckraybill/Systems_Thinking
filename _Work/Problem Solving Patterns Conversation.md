
Problem Solving Patterns
Here are the core patterns used across math, engineering, coding, logic, and everyday decisions:
1. Divide and Conquer
Break a large problem into smaller subproblems, solve each independently, then combine.
Example: Sorting algorithms, debugging a complex system
2. Reduce / Transform
Convert an unfamiliar problem into one you already know how to solve.
Example: "This scheduling problem is really just a graph coloring problem"
3. Work Backwards
Start from the desired outcome and reason in reverse to find the path.
Example: Planning a project deadline, solving geometry proofs
4. Find the Invariant
Identify what stays constant through a process — often reveals the solution.
Example: Loop invariants in algorithms, conservation laws in physics
5. Brute Force → Optimize
Solve it naively first, then look for patterns to speed it up.
Example: O(n²) solution first, then refine to O(n log n)
6. Abstraction
Ignore irrelevant details and focus on the essential structure.
Example: Modeling a city's traffic as a weighted graph
7. Analogical Reasoning
Ask: "Have I seen something like this before?" and apply what worked.
Example: Recognizing that a new business problem mirrors a past one
8. Constraint Relaxation
Temporarily remove constraints to find a simpler solution, then add them back.
Example: "What if budget were unlimited?" → then work constraints in
9. Inversion
Instead of solving the problem directly, solve for what you want to avoid.
Example: "What would make this project fail?" → eliminate those risks
10. Decompose by Cases
Split into exhaustive, non-overlapping cases and handle each.
Example: Proofs by cases, if/else logic trees
11. Minimum Viable Approach
Solve the simplest version first, then generalize.
Example: Solve for n=1, then n=2, then spot the pattern
12. Second-Order Thinking
Ask "And then what?" — trace consequences beyond the immediate step.
Example: Policy decisions, system design trade-offs
Meta-principle: Most expert problem solvers cycle through these fluidly rather than applying them mechanically. The skill is in recognizing which pattern fits — which comes with practice and deliberate pattern exposure.
Want me to go deeper on any of these, or apply them to a specific domain?

But how do align it to a problem

Great question. The key is diagnosis before solution — you match the pattern to the shape of the problem, not the topic.
A Simple Diagnostic Process
Step 1: Characterize the problem
Ask a few questions:
Is it too big to see clearly? → Divide and Conquer
Do I know what the answer should look like but not how to get there? → Work Backwards
Does it feel familiar, just disguised? → Reduce / Transform
Am I stuck because there are too many constraints? → Constraint Relaxation
Is the direct approach too complex? → Inversion or Brute Force first
Step 2: Try the pattern on a small version
Don't apply it to the full problem yet. Test it on a simplified or concrete case to see if it gains traction.
Step 3: Notice if you're making progress
If the pattern is right, the problem starts to open up — you see structure you didn't before. If it stays opaque, switch patterns.
A Quick Example
Say your problem is: "Our app is slow and users are complaining."
Too broad to attack directly → Divide and Conquer (split into: database? network? frontend? rendering?)
Once isolated → Brute Force → Optimize (measure everything, then target the worst offender)
If the fix seems to create new problems → Second-Order Thinking (what breaks if I cache aggressively?)
The honest truth is that alignment is mostly a feel you build over time by solving lots of problems and reflecting on why a particular approach worked. But the diagnostic questions above give you a starting point when you're stuck.
Want to try it on a specific problem you're working on?


I have to fit monthly aggregated data in the same table with incoming hourly data. Daily data is stored by time zone while hourly stays in utc. I have to be able to aggregate hourly by hour excluding the existing daily data. Or aggregate by daily across the threshold of hourly and daily. Rather than fixing the problem. What approaches fit and how do I apply them


Good framing. Let's diagnose the shape of this problem first.
What Kind of Problem Is This?
You have three tensions:
Heterogeneous granularity — hourly vs daily living together
Timezone mismatch — UTC vs local time creates boundary ambiguity
Aggregation that must respect data source boundaries — you can't double-count or blend inappropriately
This is fundamentally a boundary and classification problem dressed as a storage problem.
Patterns That Fit
1. Find the Invariant
What stays true regardless of granularity or timezone?
The invariant here is UTC epoch time. Every row, whether hourly or daily, represents a span of real time. Store or derive the UTC start/end of every row — that becomes the universal key for any aggregation logic. The timezone offset becomes metadata, not identity.
Apply it by: adding utc_start, utc_end columns to all rows, even daily ones. Now aggregation logic works on one axis.
2. Decompose by Cases
Your aggregation queries always fall into one of three cases:
Pure hourly range — entirely within the hourly data region
Pure daily range — entirely within the daily data region
Spanning range — crosses the threshold between them
Apply it by: writing three explicit query paths and a routing condition based on the requested range vs the threshold timestamp. Don't try to write one query that handles all three — that's where complexity explodes.
3. Abstraction
Ignore how the data was collected and focus on what it represents: a value attributed to a time interval.
Apply it by: treating every row as (interval_start, interval_end, value, grain_type). Your aggregation logic operates on intervals, not on "hourly" or "daily" as special concepts. The grain_type flag just tells you which case you're in.
4. Constraint Relaxation
You're constrained by the fact that daily data is timezone-anchored. Temporarily relax that — ask: if everything were UTC, what would the schema and query look like? Get that working cleanly. Then add timezone handling back as a translation layer at the edges, not embedded in the core logic.
Apply it by: building your aggregation logic in UTC first, then wrapping timezone conversion only at input (when daily data enters) and output (when you display results).
5. Inversion
Ask: what would make this go wrong?
Double-counting hours that fall within a day already stored as daily
A spanning query that misattributes partial days
Timezone boundary drift where a "day" in local time straddles two UTC days
Apply it by: these failure modes tell you exactly what your query logic must guard against. Each one becomes an explicit exclusion condition or join filter.
How They Work Together
The practical sequence is:
Abstraction → define a unified interval model in the schema
Find the Invariant → anchor everything to UTC under the hood
Decompose by Cases → route queries based on range vs threshold
Inversion → use the failure modes as test cases before you ship
Constraint Relaxation → if it gets messy, strip timezone out, solve clean, reintroduce
The through-line is: don't fight the heterogeneity, classify it. The moment you explicitly name the three cases and the invariant axis, the problem becomes a routing problem rather than a unification problem — and routing is much easier to reason about.
Want to go deeper on any of the cases or the schema structure?