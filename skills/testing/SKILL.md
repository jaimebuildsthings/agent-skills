---
name: testing
description: Decides whether a test is worth having, and the cheapest level that proves it. Use before writing, changing or deleting any test, when a test or CI run fails or flakes, and when reviewing tests or planning how to test a change.
---

# Testing

A test is a cost: to write, run, read and maintain. It pays for itself by catching a bug in **our** code that nothing cheaper catches. The goal is confidence per unit of cost, so a smaller suite with the same confidence is the better suite.

For test-first work, the `tdd` skill runs the loop, if it is installed. This skill decides what deserves a test, and at which level.

## Adding or changing a test

### 1. State the claim

Finish this sentence: "This proves that our `<code>` does `<behavior>` when `<condition>`, and it would catch `<realistic bug>`."

The claim is ready when all of these hold:

- The subject is code we own. A library, framework, compiler or remote service working as documented is its owner's claim to prove.
- The behavior is one a caller or user can observe.
- The bug is one somebody could plausibly introduce. Branches, parsing, boundaries, error paths, security rules and past bugs qualify. Getters, constants and plain delegation rarely do.
- No existing test, type or lint already catches it.

If it fails any of these, skip the test and say why in one line.

### 2. Pick the cheapest level that can prove it

Go down this list and stop at the first level that can prove the claim:

1. **Type or lint**: make the bug impossible to write.
2. **Unit**: one process, no network, no sleeping. The default, and most of the suite.
3. **Narrow integration**: one real boundary that we own the near side of (database, filesystem, subprocess, our own server on localhost), everything else faked.
4. **End to end**: the assembled system, for a critical path.

When logic is stuck behind I/O, extract it into a function and unit test that.

Levels 3 and 4 are expensive: use one only when absolutely necessary. The case for it is a claim about the boundary itself, such as wiring, configuration, serialization, a real query, or a sandbox rule that the operating system enforces. Before writing one, tell the user what it proves that a unit test cannot, and what it costs (run time, setup, ways to flake).

At the expensive levels:

- Check only what the cheaper levels could not. Edge cases stay in unit tests.
- Extend an existing test that has the same setup, and let one costly setup serve several related checks.

### 3. Write it

Read [writing.md](writing.md) before writing or editing test code: the rules for structure, test doubles and remote services.

### 4. See it fail

Run it against the missing or broken behavior and watch it go red for the reason in the claim. A test that has never failed has proved nothing.

Done when the claim is stated, the test has been red, and it is now green.

## A test fails or flakes

Read [failures.md](failures.md) before touching the code or the assertion: how to find the cause and what to do about each one.

## Pruning

Read [pruning.md](pruning.md) when reviewing or deleting tests, or when you notice a low-value test near the one you are working on.

## Reporting

Keep it to a line or two: what is now proved, at which level, and what is left untested on purpose.
