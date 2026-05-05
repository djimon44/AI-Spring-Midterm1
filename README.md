# Transfer Plan — Course Equivalency Web App

A single-file HTML application that helps a Computer Science student plan a
transfer to another academic program by mapping passed courses to equivalent
courses in the target program.

> **Stack:** plain HTML, embedded CSS, embedded JavaScript. No frameworks, no
> external files, no build step. Open `index.html` in any modern browser.

---

## Table of Contents

1. [Overview](#overview)
2. [How to Run](#how-to-run)
3. [Features](#features)
4. [Data Model](#data-model)
5. [The Equivalency Algorithm](#the-equivalency-algorithm)
6. [File Structure](#file-structure)
7. [Future Improvements — Automatic Syllabus Comparison](#future-improvements--automatic-syllabus-comparison)

---

## Overview

The app displays the student's complete course history (from the Argus system),
lets the user pick a target academic program from a dropdown, and — on clicking
**Transfer** — generates an equivalency table that pairs each passed course
with its closest match in the target program. Courses with no reasonable match
are labelled `N/A`.

| Element            | Purpose                                                         |
| ------------------ | --------------------------------------------------------------- |
| Course table       | Shows every Argus course + 5 added courses with pass status     |
| Current program    | Shown in a badge — `Computer Science`                           |
| Target dropdown    | Lists the other 3 programs (excludes the current one)           |
| Transfer button    | Renders the equivalency table for the selected target program   |
| Equivalency table  | 2 columns: source course → target equivalent (or `N/A`)         |

## How to Run

```bash
# from the project root
open index.html         # macOS
start index.html        # Windows
xdg-open index.html     # Linux
```

No installation, no server, no dependencies.

## Features

- **Auto-rendered course list** — populated from a JS array on page load.
- **Pass status pills** — green `Yes` / red `No` for at-a-glance scanning.
- **Program selector** — automatically excludes the current program.
- **Transfer action** — validates that a target program is selected, then
  builds the equivalency table.
- **Passed-only filter** — courses still in progress are excluded from
  equivalency results.
- **Graceful unmatched cases** — rendered as a grey italic `N/A`.

## Data Model

Each course is a plain object:

```js
{ name: "Calculus II", passed: true }
```

The equivalency table is a nested object keyed first by target program, then
by source course name:

```js
const equivalencies = {
  "Computer Engineering": {
    "Calculus II": "Calculus II",
    "Computer Organization": "Computer Architecture",
    // ...
  },
  "Civil Engineering": { /* ... */ },
  "Electrical and Electronics Engineering": { /* ... */ }
};
```

Look-up is a single `map[course.name]` access — `O(1)` per course.

---

## The Equivalency Algorithm

The current implementation uses a **manually curated mapping table** — one
table per target program. The mapping was built by classifying every passed
Computer Science course into one of four categories and applying a different
rule per category.

### Step 1 — Filter

```text
Input:  full course list
Filter: keep only c.passed === true
Output: 30 source courses
```

In-progress / failed courses are dropped because no transfer credit has been
earned yet.

### Step 2 — Classify Each Source Course

| Category                  | Examples                                               | Mapping rule                                                  |
| ------------------------- | ------------------------------------------------------ | ------------------------------------------------------------- |
| **Universal foundation**  | Calculus I/II/III, Linear Algebra, Physics I/II        | Maps to the equivalent course in *every* engineering program. |
| **CS-shared**             | Programming, OOP, Data Structures, Networks, OS        | Maps to the corresponding course **only** when the target program covers it (e.g. Computer Engineering yes, Civil no). |
| **Soft / general ed**     | Cyberlaw and Ethics, English C1-1/C1-2                 | Maps to the target's `Engineering Ethics` / `Technical English` slot in every program. |
| **Domain-specific or unique** | Drones, Modern Thought, Academic Techniques, Cyber Security | Maps only when the target has a near-equivalent (e.g. `Drones` → `Unmanned Systems` in EE); otherwise `N/A`. |

### Step 3 — Look Up & Render

```js
courses
  .filter(c => c.passed)
  .forEach(c => {
    const eq = equivalencies[targetProgram][c.name];
    render(c.name, eq ?? "N/A");
  });
```

### Mapping Heuristics Used

1. **Name similarity** — when both programs share a near-identical course
   title (`Calculus II` ↔ `Calculus II`), they are mapped 1:1.
2. **Topic overlap** — semantically related courses are mapped even when the
   names differ (`Computer Organization` ↔ `Digital Logic Design` in EE,
   `Computer and Data Networks` ↔ `Communication Systems` in EE).
3. **Generalisation** — broad CS courses are mapped to the closest
   discipline-specific equivalent (`Introduction to Programming` ↔
   `Programming for Engineers`).
4. **Conservative N/A** — when no defensible overlap exists (e.g.
   `Web Technologies` in Civil Engineering), the cell is left as `N/A`
   rather than forcing a weak match.

### Limitations of the Current Approach

- The mapping table is **manually authored** — it does not scale beyond a
  handful of programs.
- Decisions are based on **course names only** — actual learning outcomes,
  ECTS credit weight, and prerequisite chains are ignored.
- Adding a new program requires a developer to extend the JS object.
- A renamed course in Argus silently becomes `N/A` until the table is
  updated.

These limitations are exactly what the next chapter aims to solve.

---

## Future Improvements — Automatic Syllabus Comparison

The biggest improvement is to **eliminate the hand-written mapping table** and
let the program build it automatically by reading actual syllabi. This chapter
describes an end-to-end algorithm and shows where AI does the heavy lifting.

### Goal

> Given two program catalogues — *source* and *target* — produce an
> equivalency table without human curation, with a confidence score per row.

### Pipeline at a Glance

```
[Syllabus PDFs]
      │
      ▼
┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│  1. Ingest   │──▶│  2. Extract  │──▶│  3. Embed    │──▶│  4. Match    │
└──────────────┘   └──────────────┘   └──────────────┘   └──────────────┘
                                                                │
                                                                ▼
                                                       ┌────────────────┐
                                                       │ 5. AI Reviewer │
                                                       └────────────────┘
                                                                │
                                                                ▼
                                                    Equivalency table + scores
```

### Step 1 — Ingest

Load the official syllabus document for each program. Sources can be:

- PDF exports from the registrar's office
- HTML pages on the university website
- Structured data in an internal API (preferred when available)

```python
syllabi = {
    "Computer Science": load("cs_syllabus.pdf"),
    "Computer Engineering": load("ce_syllabus.pdf"),
    # ...
}
```

### Step 2 — Extract Structured Data

Use an LLM (e.g. Claude) to parse each syllabus into a normalised schema.
This is the step that replaces brittle regex-based parsing.

```json
{
  "course_code": "CS201",
  "title": "Algorithms and Data Structures",
  "ects": 6,
  "level": "undergraduate",
  "prerequisites": ["CS101", "MATH102"],
  "learning_outcomes": [
    "Analyse asymptotic complexity of algorithms",
    "Implement and apply common data structures",
    "Design divide-and-conquer and dynamic-programming solutions"
  ],
  "topics": ["sorting", "graphs", "trees", "complexity"]
}
```

Prompt sketch:

```
You are parsing a university course syllabus. Return JSON with the
fields: course_code, title, ects, level, prerequisites,
learning_outcomes (array of clauses), topics (array of keywords).
Do not invent fields. Use null for missing values.
```

### Step 3 — Embed

For every course, build a semantic vector from `title + learning_outcomes +
topics`. Use a sentence-embedding model (e.g. `text-embedding-3-large` or an
open model like `bge-m3`).

```python
def course_vector(course):
    text = course["title"] + "\n" + "\n".join(course["learning_outcomes"])
    return embed(text)
```

The result is two sets of vectors:

| Set         | Size | Notes                          |
| ----------- | ---- | ------------------------------ |
| Source (CS) | ~30  | Student's passed courses       |
| Target (CE) | ~40  | Full target program catalogue  |

### Step 4 — Candidate Matching

For each source course, compute cosine similarity against every target
course and keep the top-k candidates.

```python
def candidates(src, target_courses, k=3):
    sims = [(t, cosine(src.vec, t.vec)) for t in target_courses]
    return sorted(sims, key=lambda x: -x[1])[:k]
```

Heuristic gating:

- **High confidence** (`sim ≥ 0.85`) → accept directly.
- **Medium confidence** (`0.65 ≤ sim < 0.85`) → send to Step 5 for AI review.
- **Low confidence** (`sim < 0.65`) → mark as `N/A`.

### Step 5 — AI Reviewer (the key step)

Embedding similarity catches *topical* overlap but misses pedagogical
nuances (depth, prerequisites, ECTS weight). Hand the medium-confidence
pairs to an LLM with both syllabi in context and ask for a verdict.

Prompt sketch:

```
You are an academic credit-transfer reviewer.

Source course (Computer Science):
{full source syllabus JSON}

Candidate equivalent (Computer Engineering):
{full candidate syllabus JSON}

Decide whether the source course can substitute for the candidate.
Answer with JSON:
{
  "equivalent": true | false,
  "confidence": 0.0 - 1.0,
  "rationale": "<one paragraph>",
  "missing_outcomes": ["..."]
}

Apply these rules:
- Reject if ECTS credit difference exceeds 2.
- Reject if more than 30% of the candidate's learning outcomes are
  not covered by the source.
- Accept partial matches only when prerequisites also match.
```

The LLM's structured output drives the final table. The `rationale` and
`missing_outcomes` fields make every decision explainable to a human
academic advisor — which is essential for institutional adoption.

### Step 6 — Output

Render the equivalency table exactly as today, with two new columns:

| Source course | Target equivalent | Confidence | Notes |
| ------------- | ----------------- | ---------- | ----- |
| Algorithms and Data Structures | CE Algorithms      | 0.94 | Direct match |
| Computer Organization          | Digital Logic Design | 0.71 | Source covers ISA but lacks lab component |
| Drones                         | N/A                  | —    | No equivalent in target catalogue |

### Why AI Helps Here

| Problem                           | Traditional approach        | AI-assisted approach                                |
| --------------------------------- | --------------------------- | --------------------------------------------------- |
| Different naming conventions      | String similarity (fragile) | Embeddings capture meaning, not surface form        |
| Curriculum drift between years    | Manual re-mapping           | Re-running the pipeline rebuilds the table         |
| Subjective transfer decisions     | Committee meetings          | LLM produces structured rationale a committee can review |
| Scaling to dozens of programs     | `O(n²)` manual work         | Embedding + LLM cost scales linearly                |
| Explainability                    | Opaque committee notes      | Every row carries machine-generated rationale       |

### Roadmap

1. **MVP** — implement steps 1–4 over a single program pair, render results.
2. **Reviewer integration** — wire up step 5, store rationales in a JSON
   audit log.
3. **Human-in-the-loop UI** — let an academic advisor accept / reject /
   edit each row; capture the edits as training data.
4. **Continuous evaluation** — measure agreement between LLM verdicts and
   advisor decisions; tune the confidence thresholds.
5. **Multi-institution** — extend the schema to handle credits from external
   universities, not just internal programs.

### Risks & Mitigations

- **Hallucination** — mitigated by forcing the LLM to quote learning
  outcomes verbatim in `rationale`.
- **Privacy** — syllabi are public; no student data is sent to the LLM.
- **Cost** — embeddings are cheap; LLM calls are reserved for the medium-
  confidence band (typically 20–30% of pairs).
- **Final authority** — the system is decision-support, not a replacement
  for the registrar. Every output must be approved by a human before being
  applied to a transcript.

---

*End of README.*
