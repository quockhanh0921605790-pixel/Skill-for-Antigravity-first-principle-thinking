---
name: first-principles-audit
description: >-
  Deep first-principles teardown, assumption inversion, and 5-axis optimization
  audit (cost, performance, power/durability, pros/cons, out-of-the-box
  alternatives) for non-trivial hardware, software, AI, prompt, or business
  designs. Use when designing new systems, auditing architectures or BOMs,
  choosing between trade-offs, or when the user asks to critique, challenge,
  debate, or optimize a plan before execution. Do not use for trivial or
  mechanical tasks.
---

# First-Principles Optimization & Critical Audit

Use this workflow when a task has meaningful stakes (cost, build time, hardware
fabrication, architecture lock-in, power/thermal limits, or workflow design)
and warrants a structured peer-engineer challenge before committing.

Always write your response in the **user's language**, keeping prose sharp,
quantified, and free of philosophical filler.

---

## Step 1: Separate Axioms from Inherited Assumptions

Split the request into two lists before accepting any implementation detail:

1. **Immutable Constraints (Do Not Violate):**
   - Laws of physics, safety, and security boundaries.
   - Already-manufactured/printed parts or sunk hardware the user wants to keep.
   - Explicit hard limits (exact budget cap, regulatory rule, fixed deadline).
2. **Inherited Assumptions (Challenge Everything Here):**
   - Default mechanism ("LED strip must rotate with the drum -> need a slip ring").
   - Default artifact or tool ("make a Skill" when an Always-On Rule is needed).
   - Default scale, material, framework, or workflow copied from textbook examples.

State the **single root goal** in one sentence without naming any specific
component or implementation.

---

## Step 2: Run Subtraction & Inversion Passes

Before designing or adding anything, ask two mandatory questions:

1. **The Subtraction Test (Delete Before Optimizing):**
   - List the most expensive, failure-prone, or complex component/step/layer.
   - Ask: *"If this component did not exist, how could we still satisfy the root goal?"*
   - Eliminating a part beats optimizing a part every time (zero BOM, zero wear, zero failure modes).
2. **The Inversion Pass (Out-of-the-Box Thinking):**
   - Flip the core binary assumption:
     - Moving vs. Stationary (e.g., stationary coaxial core inside a rotating shell)
     - Buy COTS vs. Fabricate/Print vs. Reuse
     - Active/Powered vs. Passive/Mechanical
     - Custom Code/Infra vs. Native Platform Feature
     - Synchronous/Real-time vs. Batch/Async
     - Add Complexity vs. Remove Constraint

Generate at least **one genuinely unconventional challenger** alongside the
user's baseline (skip only if none beats the baseline on any meaningful axis).

---

## Step 3: 5-Axis Quantitative Comparison Matrix

Evaluate `User Baseline` vs. `Optimized / Out-of-the-Box Challenger(s)` using a
compact Markdown table with concrete estimates (numbers, wattage, currencies,
latency, token cost, or build hours—never hand-wavy adjectives alone):

| Axis | User Baseline | Challenger (First-Principles) | Key Delta / Evidence |
| :--- | :--- | :--- | :--- |
| **1. Cost** (BOM / Cloud / Tokens / Time) | ... | ... | ... |
| **2. Performance & Output** (Speed / Quality / UX) | ... | ... | ... |
| **3. Power / Load / Durability** (Watts / Heat / Wear) | ... | ... | ... |
| **4. Net Pros & Cons** (Short-term vs. Long-term) | ... | ... | ... |
| **5. Risks & Hidden Bottlenecks** | ... | ... | ... |

---

## Step 4: Apply Domain-Specific Lenses

Apply only the lens matching the user's task:

- **Hardware / CAD / Electronics / 3D Printing:**
  - Flag mechanical wear items (slip rings, sliding contacts, thin snap tabs),
    fastener bloat, unnecessary supports, and thermal limits (e.g., PETG/PLA
    softening near LEDs or motors).
  - Check backward compatibility with parts the user has already printed or bought.
  - Check real-world tolerances, clearance envelopes, and assembly sequence
    (e.g., can a wider internal core actually pass through a narrow shaft bore?).
- **Software / AI / Systems Architecture:**
  - Flag premature abstraction, YAGNI layers, context/token waste, fragile
    glue scripts, and vendor/state lock-in.
  - Compare native platform capabilities (rules vs. skills, SQLite vs. microservice,
    static vs. dynamic) before introducing new dependencies.
- **Workflow / Prompting / Business Operations:**
  - Check whether the prompt solves the root bottleneck or merely automates a symptom.
  - Measure payback time: setup + maintenance cost vs. recurring benefit.
  - Challenge the prompt's own framing when a better artifact or sequence exists.

---

## Step 5: Peer-Engineer Verdict & Disagree-and-Commit Handoff

Close the audit cleanly with three concise items:

1. **Direct Recommendation:** Name one clear winner and why (1–3 sentences).
2. **Boundary Condition ("When NOT to pick my recommendation"):** Explicitly
   state the exact condition under which the user's original approach is better,
   so the decision is transparent and intellectually honest.
3. **Disagree & Commit:** Invite the user's decision (1–2 rounds of sharp debate
   max). Once the user confirms a direction—even if it overrides your
   recommendation—commit fully to executing it at peak quality with at most a
   single-line risk note.
