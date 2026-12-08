# Cognitive Load When Reading Code and Prose

**Scope Cognitive Load (SCL)** asks what a reader must take in to summarize a scope by its purpose. **Contextual Cognitive Load (CCL)** asks what context a reader must bring to a particular point to understand what they are reading. The same distinction applies to code and prose, but what counts as a unit differs.

## The organizing principle: read from the top down

Give readers a way into material they do not yet know how to organize. Start with the simplest accurate account that serves their goal: the purpose of a program, the result of an explanation, or the situation a description or narrative is about. Then reveal the major steps or relationships, and put the mechanics, evidence, and exceptions at deeper levels. Readers can form a mental model before deciding which parts need a closer look.

Start with a useful abstraction, not just a label. The first layer should make sense on its own and let a reader stop if it answers their question. Each deeper layer should say what it explains and supply enough context to enter it. If a detail is necessary to understand the first layer correctly, keep it there. The goal is to reduce what the person must process to get what they came for, not to make the page look more structured or to lower a score by hiding material.

## Scope Cognitive Load (SCL)

**Working definition:** The number of units a reader must account for to understand a scope well enough to summarize what it does or says. The summary is the result of that work, not the unit of measurement.

### Counting rules for code

- Count one unit per declaration, control-flow construct, expression statement, jump, or return. Count an expression-bodied function's body as one expression. Do not recurse into subexpressions: `const sum = a + b;` is one declaration, not a declaration plus an addition.
- Count a control-flow construct and its body separately. A `for` header is one SCL unit: its initializer, condition, and update do not add separate units. Likewise, `if (ready) send();` counts as two units regardless of line breaks: the conditional and the call statement.
- Include nested control-flow blocks in the enclosing score. A loop body or a conditional block can also be scored on its own; its units are already included in the enclosing score, so do not add them a second time.
- Score nested function bodies separately. The containing scope counts the declaration, not the function body's units. At a call site, count the statement that contains the call, not the called function's implementation.

### Group related operations

Suppose `start` and `end` are points with horizontal (`x`) and vertical (`y`) coordinates:

```ts
// Compute the displacement from start to end.
const dx = end.x - start.x;
const dy = end.y - start.y;
```

The comment gives the reader a useful summary: **compute the displacement**. The group still contributes **two SCL units**: two declarations that the reader must account for before relying on the summary. The distinction between `x` and `y` still matters when checking the arithmetic or reading a later expression that uses one component specifically.

A comment helps when it names a meaningful group and tells the reader what to retain. A blank line can mark the group's boundary. A comment that only restates the code does not do the same work, and a comment cannot hide details the reader still needs to track.

### Group operations behind a function boundary

Suppose `grid` is a list of text rows, where `#` marks a tree. Building a list of tree coordinates takes several steps: iterate over the rows and columns, identify tree markers, and collect their positions. A caller that only needs the result can read those steps as one operation:

```ts
const trees = findTrees(grid);
```

This declaration contributes one SCL unit to the caller. The loops and checks contribute to the helper's score instead. A comment names a group of operations that remain in scope; extracting a helper moves those operations across a boundary. The helper is useful when its name and contract let the reader continue without inspecting its body.

## Contextual Cognitive Load (CCL)

**Working definition:** The number of distinct facts and reasoning steps a reader needs to hold together to understand a particular point in the code, including the relevant context from outside that point. Identify the point being scored, such as an expression, statement, or condition.

Start at the point being read and trace what its meaning depends on: the current operation, the values it uses, the loops and conditions that govern it, and the purpose of the enclosing scope. A pure function provides a useful outer boundary: who calls it and what they do with its result are normally outside the frame. Count only what is needed here, not everything encountered so far. An earlier check matters if its guarantee explains the current code; the details of an earlier calculation can be dropped if the meaning of its result is enough.

### Example: Count what the reader needs together

This function counts pairs of readings where a later reading is at least five units higher than an earlier one. The input is an array of measurements ordered by time.

```ts
function countRises(readings: number[]): number {
    let count = 0;
    for (let earlier = 0; earlier < readings.length; earlier++) {
        for (let later = earlier + 1; later < readings.length; later++) {
            const rise = readings[later] - readings[earlier];
            if (rise >= 5) count++;
        }
    }
    return count;
}
```

The function body has **SCL 7**: declare the counter (1), enter two loops (2), declare the rise (1), test the threshold (1), increment the counter (1), and return it (1). “Count qualifying pairs” summarizes the function, but does not reduce its score to one.

For the expression `readings[later] - readings[earlier]`, one breakdown gives **CCL 6**:

1. The function compares pairs of readings.
2. The outer loop holds the first index fixed.
3. The inner loop visits indices after that first index.
4. `readings[earlier]` is the starting measurement for the current pair.
5. `readings[later]` is the ending measurement for the current pair.
6. Subtracting start from end gives the signed change.

The current count and the threshold of five matter elsewhere, but not for understanding this subtraction. Similarly, a helper call can stand for one operation without having CCL 1: the reader may still need to understand the arguments, the contract, and why the result is needed here.

### Review control-flow headers in their own right

A control-flow header can contain logic that is not visible in its body. When reviewing CCL, look at the header itself instead of relying on an annotation on the first statement inside the block. For a `for` loop, ask what the initializer selects, what the condition includes or excludes, and what order the update produces. Count their meaning, not just the presence of three clauses. In particular, check whether bounds or traversal order explain an early return or a fallback.

```ts
function lastNegativeIndex(values: number[]): number {
    for (let i = values.length - 1; i >= 0; i--) {
        if (values[i] < 0) return i;
    }
    return -1;
}
```

The body of `lastNegativeIndex` has **SCL 4**: the loop header (1), the conditional (1), the early return (1), and the fallback return (1). The loop header alone has **one SCL unit**, but one reading gives it **CCL 5**:

1. The goal is to find the last negative value, not just any negative value.
2. `i` is the index of the candidate being tested.
3. `values.length - 1` starts at the last valid index.
4. `i >= 0` includes index zero and stops the scan before an invalid index.
5. `i--` visits earlier indices without skipping any, so the first match is the last one in array order.

The body tests whether the candidate is negative. That test does not, by itself, explain why returning immediately gives the right answer; the traversal order does.

## Applying SCL and CCL to prose

Treat a continuous explanation without delegation as **one scoring scope**: the whole text under review. Headings and paragraph breaks alone help the reader navigate but do not create boundaries like function calls. If you show subtotals for parts of the text, include every unit in the overall score once. Do not count a heading as an extra unit merely because it labels a group; count any independent claim the heading itself makes.

### Count the original before rewriting it

1. **Read in source order.** Quote each original sentence and identify it by line and sentence number when annotating. A visual line wrap is not a new source line. Do not reorder the argument, split it into new thematic sections, or replace it with a cleaner summary before scoring.
2. **Count one SCL unit per distinct claim, action, or independently checkable condition.** A sentence can contain several units; a single claim can span several sentences. Do not count every descriptive phrase as a separate unit. If the text explicitly restates a claim later, count that occurrence too. Examples or explanations added by the reviewer are not source units.
3. **Track what the reader knows at each point.** A name, heading, or opening promise may say what is coming without explaining it. Once the source establishes an idea, the reader can carry it forward as a summary rather than keeping every detail active. That can reduce later CCL; it does not erase the earlier SCL units. If a later claim depends on a specific earlier detail, bring that detail back into its CCL.
4. **Separate annotation from revision.** Identify missing premises, ambiguous references, and work the reader must infer. Record that reasoning in the CCL annotation, not as statements the source explicitly made. You can propose new headings or clearer wording after scoring the original; score the revision separately if you want to compare them.

### Example: One paragraph, several units

> The valve closes automatically. If the water drops below the mark, the sensor sends a signal and the valve closes. The valve closes without manual intervention.

| Source | Units counted |
| --- | --- |
| Sentence 1 | (1) The valve closes automatically. |
| Sentence 2 | (2) The water drops below the mark; (3) the sensor sends a signal; (4) the valve closes. |
| Sentence 3 | (5) The valve closes without manual intervention. |

The paragraph has **SCL 5**. Sentence 1 states the behavior but does not explain the mechanism. In sentence 2, the reader has to follow the trigger, the signal, and the closure. For the closure in that sentence, one CCL breakdown is **3**: the water crossed the threshold, the sensor signaled, and the reader infers that the signal triggers closure. The causal link is part of understanding the sentence, not an additional explicit SCL unit. Sentence 3 restates the opening claim; it is still an encounter with that claim. Adding a heading such as “Automatic shutoff” would make the paragraph easier to locate without reducing its SCL.

### Delegate details behind references

An overview can act like a main function. Give it a clear job, such as explaining what the procedure does and reporting its result. State each step at the level the reader needs, then point to the section that explains how it works. The reference label and nearby wording should tell the reader what the step takes or does and what the next step can rely on, to the extent those facts are needed in the overview.

**Test the boundary:** Can the reader skip the destination and still reach the overview's stated goal? If yes, score the reference as one delegated operation in the overview and score the destination's details in their own scope. Any separate claims actually repeated in the overview still count there. If the reader has to follow the link to make sense of the main argument, the link is navigation, not a way to exclude those details from the overview's reading path. For example, an overview can delegate a proof when its goal is to explain the procedure, but not when its goal is to establish the proof.

```md
## Overview

[Remove expired entries](#remove-expired-entries) from the list.
Report the number removed.

## Remove expired entries

An entry with no deadline never expires.
A dated entry expires at its deadline.
Remove expired entries.
```

The overview has **SCL 2**: delegate removal and report the count. The detail has **SCL 3**: the rule for missing deadlines, the rule for dated entries, and the removal action. A reader who follows the link still needs context: the task is removing entries from this list, and the deadline rules determine which entries go. That context belongs in the **CCL** of the relevant detail statements; it does not mean every detail has to be understood in the overview.

Report the **overview SCL** separately from the **full-document inventory**. Here, reading everything exposes five units across both scopes. The overview's score of two describes a shorter reading path, not the disappearance of the other three units. The same test applies to nested references: a detail section can itself delegate lower-level implementation without making it mandatory for its own goal.

### Choose references the reader can actually follow

Use the navigation the medium supports. In a Markdown renderer that supports heading anchors, link directly to the destination. In a chat reply, do not assume an anchor inside the message will work. Use a verbal reference instead: “The overview is enough to use this method. If you want to check the cutoff, see **Expiration rules** below.” Then label the destination **Expiration rules**. In plain text, the same wording works without bold. Use the same distinctive name in both places so the reader does not have to guess what the reference means.

A clickable link and a clear verbal reference can create the same reading boundary. Bold text alone cannot: it draws attention but does not tell the reader what can be deferred or where to find it. Conversely, a link that fails in the actual environment can increase navigation effort. Judge the design as the reader experiences it: can they get the answer on the first pass, find a detail when they need it, and understand it without reconstructing the entire overview?

## Using the scores

These scores are reading aids, not universal measurements. Identify the scope or point you are scoring and use the same counting rules when comparing versions. Do not sum CCL scores to get SCL: a single unit can require several facts to understand, and the same fact can recur at several points.

- **SCL:** What do I need to grasp to summarize what this scope does and why?
- **CCL:** What context do I need to bring in to understand this point?
