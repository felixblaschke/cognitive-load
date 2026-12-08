---
name: cognitive-load
description: >
  Measure, explain and reduce the cognitive load of code and prose with two
  scores: Scope Cognitive Load (SCL, what a reader must take in to summarize a
  scope) and Contextual Cognitive Load (CCL, what context a reader must hold to
  understand one point). Use when asked to score or explain SCL/CCL, to review
  code or text for readability or "how hard is this to follow", to compare two
  versions, or to write code, explanations and docs that read from the top
  down. Triggers: "cognitive load", "SCL", "CCL", "how hard is this to read",
  "make this easier to follow", "top-down".
argument-hint: "[score|review|write] <file, scope or point>"
---

# Cognitive Load

Two scores describe how hard material is to read. Both count evidence you can point to, not impressions:

- **SCL (Scope Cognitive Load):** the number of units a reader must account for to summarize what a scope does or says. Ask: *what do I need to grasp to summarize this scope and why it exists?*
- **CCL (Contextual Cognitive Load):** the number of distinct facts and reasoning steps a reader must hold together to understand one point, including context from outside it. Ask: *what do I need to bring in to understand this point?*

The scores are reading aids, not universal measurements. Always name the scope or point you score, and use the same rules when comparing versions. Never sum CCL scores to get SCL.

Pick the mode from the request:

| Mode | When | Output |
| --- | --- | --- |
| **Score** | "What is the SCL/CCL of X?", "explain the load here" | The breakdown, with every unit and context point justified. |
| **Review** | "Is this readable?", "where is this hard?", "compare these versions" | Hotspots with scores, then a revision and its own score. |
| **Write** | Writing or restructuring code, docs or a reply | Top-down material; scores only if asked. |

The full rules with worked examples are in [references/cognitive-load.md](references/cognitive-load.md). Read it before your first score in a session; the summary below is what you apply every time.

## The principle: read from the top down

Start with the simplest accurate account that serves the reader's goal: the purpose of a program, the result of an explanation, the situation a text is about. Then the major steps or relationships, then mechanics, evidence and exceptions at deeper levels. The first layer must make sense on its own and let the reader stop there. Each deeper layer says what it explains and gives enough context to enter it. A detail needed to understand the first layer correctly stays in the first layer.

The goal is less work for the reader, not a lower score. Hiding material a reader still needs behind a link, a helper or a heading makes the text worse, even if the number drops.

## SCL: count units in a scope

**Code.** One unit per declaration, control-flow construct, expression statement, jump or return. An expression-bodied function's body is one expression.

- Do not recurse into subexpressions: `const sum = a + b;` is one unit.
- A control-flow header and its body count separately. A `for` header is one unit regardless of its three clauses. `if (ready) send();` is two units.
- Nested blocks (loop bodies, branches) are included in the enclosing score. You may report them as subtotals, but never count a unit twice.
- Nested function bodies are scored as their own scope. The containing scope counts the declaration as one unit; a call site counts the statement containing the call, not the callee's body.

**Prose.** Treat a continuous text as one scope. One unit per distinct claim, action or independently checkable condition. A sentence can hold several units; one claim can span sentences. An explicit restatement counts again. Headings and paragraph breaks do not create boundaries and are not units, unless the heading itself makes a claim.

**Grouping.** A comment or blank line that names a group helps the reader but does not lower the score: two declarations under one comment are still two units. Only a real boundary moves units out of a scope: a function the caller can use by its name and contract, or a prose reference the reader can skip.

**Delegation.** A call or reference counts as **one delegated unit** in the caller if the reader can reach the caller's goal without reading the target. Score the target separately and report it as its own scope, not as a child. If the reader must follow the reference to make sense of the main argument, it is navigation, not delegation: its content stays in the caller's reading path. A reference only delegates if the reader can actually follow it in the medium (a working link, or a distinctive verbal label such as "see **Expiration rules** below" that matches the destination).

**Account for everything.** Every statement or claim in the scope's range is either counted, delegated, or explicitly excluded with a reason (for example an import that does not affect the purpose, or a debug log). Do not leave silent gaps.

## CCL: count what the reader must hold at one point

Name the point first: an expression, statement, condition, loop header, or sentence. Then trace what its meaning depends on: the operation itself, the values it uses, the loops and conditions that govern it, the purpose of the enclosing scope.

- **The point itself counts.** At least one context point describes what the assessed text does or says, so CCL is always at least 1. A loop header may need several such points (start, bound, step), each tied to the part of the header it describes.
- **Count only what is needed here.** An earlier check counts if its guarantee explains the current code. The details of an earlier calculation drop out if the meaning of its result is enough. A threshold used elsewhere in the loop does not count for an unrelated subtraction.
- **Tie each fact to its evidence.** Give the smallest location that establishes the fact: `i = 0`, not the whole loop header; the assignment that writes the array, not the comparison before it. A fact that rests on two locations is usually two facts. A fact with no single location (an inference, a causal link the reader must supply) is marked as an inference.
- **A pure function is a useful outer boundary.** Its callers and what they do with the result are normally outside the frame.
- **A helper call is not automatically CCL 1.** The reader may still need its arguments, its contract and why the result is needed here.
- **Review control-flow headers in their own right.** Ask what the initializer selects, what the condition includes or excludes, what order the update produces, and whether that order explains an early return or a fallback.
- **Prose:** track what the reader knows at each point. Once an idea is established, the reader carries it forward as a summary. If a later claim depends on a specific earlier detail, bring that detail back into the CCL. Missing premises and ambiguous references are CCL the reader pays; record them as inferences, not as claims the source made.

## Output

Report scores so another reader could recount them and arrive at the same number. Cite code by line (`file.ts:12`) and prose by line and sentence (`L3 S2`), quoting short fragments.

**SCL breakdown:**

```md
**SCL `countRises` = 7** (lines 1–10)

| # | Line | Unit | Why |
| --- | --- | --- | --- |
| 1 | 2 | `let count = 0;` | declares the counter |
| 2 | 3 | outer `for` header | visits every earlier index |
| … | | | |

Nested: inner loop body (lines 5–6) = 3, already included.
Delegated: none. Excluded: none.
```

**CCL breakdown:**

```md
**CCL at `readings[later] - readings[earlier]` (line 5) = 6**

1. The function compares pairs of readings. — line 1, signature and name
2. The outer loop holds the first index fixed. — line 3, `earlier`
3. The inner loop visits indices after it. — line 4, `later = earlier + 1`
4. `readings[earlier]` is the start of the pair. — line 5
5. `readings[later]` is the end of the pair. — line 5
6. *This point:* subtracting start from end gives the signed change. — line 5

Not needed here: the running count, the threshold of 5.
```

Mark inferences as *(inference, no source location)*. End every breakdown with what you left out and why, so the reader can challenge the boundary.

## Review workflow

1. **Score the original first, in source order.** Do not reorder, summarize or restructure before scoring. For prose, quote each sentence with its line and sentence number.
2. **Pick the points that matter.** Without a named point, score CCL at the places with the most hidden logic: loop headers, compound conditions, early returns, index arithmetic, sentences with pronouns or unstated premises. Score SCL for each function or section.
3. **Name the hotspots.** For each, say which facts the reader has to assemble and where they come from. Separate what the source states from what the reader must infer.
4. **Propose a revision.** Typical moves: put purpose and result first; extract a helper whose name and contract let the caller stop reading; name a group with a comment; bring a needed fact next to where it is used; replace a link the reader must follow with the fact itself; split a sentence that packs several conditions.
5. **Score the revision separately with the same rules** and show both numbers. Report the overview's SCL separately from the full inventory: delegating three units shortens the reading path, it does not make them disappear.

## Writing mode

When writing code, documentation or a reply, apply the principle without printing scores:

- Lead with the result or purpose; a reader who stops after the first layer has a correct, if coarse, picture.
- Give each scope one job a reader can summarize in a sentence. Extract a helper only when its name and contract let the caller continue without its body.
- Keep facts next to where they are needed; do not make the reader carry a detail across a page.
- Make loop bounds, traversal order and the reason for an early return readable from the code or a one-line comment.
- In a chat reply, refer to sections by a distinctive bold label rather than an anchor link that may not work.
