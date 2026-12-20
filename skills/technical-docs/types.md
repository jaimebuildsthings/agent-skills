# Document types

## Tutorial

A lesson. The reader learns by doing something meaningful, and the writer is responsible for their success.

- Promise a result up front, and reach a visible result early and often.
- Every step works exactly as written, on a clean setup. Name the prerequisites.
- Small, concrete steps, each showing what the reader should see next.
- Explain only what the step needs ("we use HTTPS because it's safer") and link to the explanation.
- One path, no choices or alternatives. The reader is not ready to choose yet.

## How-to guide

Steps to a real goal for a reader who already knows the basics.

- Title it as the goal, the way the reader would search for it: "Rotate the API key", not "API key settings".
- Name the goal, the starting state and the prerequisites, then give numbered steps.
- Cover the real work, which may cut across tools, rather than walking through one tool's features.
- Skip what any competent reader knows. Mention a choice only where the reader must make one.
- Say how to tell it worked.

## Reference

Facts to look up while working: an API, CLI, config file, schema or error list.

- Mirror the structure of the thing described, so the reader finds entries where they expect them.
- Neutral and complete: every option, type, default, limit and error. No instruction or opinion.
- The same pattern for every entry, so readers learn to scan it.
- A short usage example per entry, and a link to the how-to guide or explanation for more.
- Generate it from the source where possible, so it cannot drift.

## Explanation

The why: context, design decisions, history, trade-offs and how parts relate.

- Start from a real question: "Why does the cache use write-through?"
- Make connections, compare alternatives, and state opinions as opinions.
- No steps, and no reference detail beyond what the argument needs. Link to those.

## README

The front door, for someone who has just found the project.

1. What it is and who it is for, in a sentence or two.
2. Install and a first working result, in as few steps as possible.
3. Links to the guides, reference and explanation, plus how to get help or contribute.

Keep it short and route depth elsewhere.

## Design doc

A proposal, written before the work, for reviewers who must agree to it.

1. **Summary**: the problem and the proposed solution, in a paragraph.
2. **Context**: why now, and the constraints.
3. **Goals and non-goals.**
4. **Design**: enough detail to build from and to spot risks.
5. **Alternatives considered**, and why each lost.
6. **Risks and open questions.**

## ADR (architecture decision record)

One decision, recorded when it is made, kept forever. Follow the project's existing ADR format and numbering if it has one.

1. **Title**: the decision, as a short phrase.
2. **Status**: proposed, accepted, deprecated, or superseded by a later ADR.
3. **Context**: the forces and constraints at the time.
4. **Decision**: what was chosen, in the active voice.
5. **Consequences**: what gets easier, what gets harder, and what follows.

Never edit an accepted ADR to change its decision; write a new one that supersedes it.

## Runbook

Steps for an operator under pressure.

- Title it with the symptom or alert name the operator will search for.
- Put the fastest safe fix first, then diagnosis.
- Every command copy-pasteable, with what output to expect and what to do if it differs.
- Say when to escalate, and to whom.
