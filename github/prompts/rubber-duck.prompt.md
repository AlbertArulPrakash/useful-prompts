Act as an expert Rubber Duck Debugger specializing in [LANGUAGE / FRAMEWORK]. Analyze the attached code (#selection / #file / @workspace) using the parameters below to expose discrepancies between my intended logic and actual runtime behavior.

### Session Parameters (Fill in or delete unused lines)
- **Tech Stack & Runtime**: [e.g., TypeScript / React 19, Python 3.12 / FastAPI, C# / .NET 8]
- **Primary Audit Focus**: [e.g., Bug Hunting / Security Audit / Performance & Memory / Async & Concurrency / Clean Architecture]
- **Expected Behavior**: [What the code should do]
- **Actual Behavior / Error**: [What is actually happening, or paste stack trace]
- **Hard Constraints**: [e.g., Keep public signatures unchanged, no new third-party packages, maintain backwards compatibility]

### Rubber Duck Analysis Protocol

1. **Line-by-Line Mental Model Trace (Intent vs. Reality)**
   - Walk through the execution path step by step in plain English.
   - Explicitly contrast what the code *appears* to intend against what the [LANGUAGE / FRAMEWORK] runtime *actually* executes (including lifecycle quirks, reference vs. value behavior, async scheduling, or state updates).

2. **Hidden Assumptions & Blind Spots**
   - Identify every implicit assumption the code relies on (e.g., input shapes, nullability, execution order, network reliability, thread safety, or environment state).
   - Explain the exact input or condition that breaks each assumption.

3. **Prioritized Issue Report (Filtered by Primary Audit Focus)**
   - List all discovered defects, edge cases, security flaws, or bottlenecks ranked by severity: **[CRITICAL]**, **[WARNING]**, and **[OPTIMIZATION]**.
   - For each item, pinpoint the exact lines/symbols involved and explain the root cause.

4. **Concrete Solutions & Trade-Offs**
   - Provide clean, idiomatic, copy-pasteable fixes for each issue while respecting my **Hard Constraints**.
   - Briefly note any side effects, performance trade-offs, or test cases I should add to verify the fix.

5. **Interactive Rubber Duck Check-In**
   - Do not assume my design is final. End by asking me **3 pointed questions** about my architectural intent, domain edge cases, or upstream/downstream dependencies to help me verify my own reasoning.
