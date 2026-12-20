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

- **Through the public interface**, asserting on results and state. It should survive a refactor that keeps behavior.
- **Expected values are literals** from the spec or a worked example, not recomputed the way the code computes them.
- **Straight-line and self-contained**: the values that matter are visible in the test, even if that repeats a line or two.
- **One behavior per unit test**, with a name that states it, and a failure message that shows expected and actual.
- **Hermetic**: it passes with the network cable pulled. Control the clock, randomness, ports and temporary folders. Wait for a condition with a deadline, never for a fixed time.
- **Real code first**, then a fake, then a stub. Keep mocks that check calls for when the call is itself the behavior, such as "sends one email". Needing several doubles means the design or the level is wrong.

For a remote service, test our side: the request we build, how we handle its replies (success, refusal, timeout, garbage), and whether we allow the connection. Fake the service at the network edge. If a fake could drift from the real API, check that in a separate scheduled job that does not block merges.

### 4. See it fail

Run it against the missing or broken behavior and watch it go red for the reason in the claim. A test that has never failed has proved nothing.

Done when the claim is stated, the test has been red, and it is now green.

## A test fails or flakes

Start with the claim, before touching the code or the assertion. Read what failed, then pick one:

| What you find | Do |
|---|---|
| Our behavior broke | Fix the code; leave the test |
| The behavior was changed on purpose | Update the test to the new claim |
| The claim is not about our code, or is covered elsewhere | Propose deleting the check |
| The claim is ours, but the test relies on something outside our control | Rewrite it to check our side only |
| The claim is ours, and the result varies by itself | Find the cause: shared state, order, time, a race, a leak |

A race can be a real bug in our code, so explain the cause before changing anything. If you only have a guess, say so and get evidence: the log, a repeat run, better failure output. Retries, longer timeouts and looser assertions hide the cause; use one only once the cause is known and the user agrees.

A flake that cannot be fixed now goes to the user: quarantine it with an owner and a date, or delete it.

## Pruning

While working on tests, propose deleting any in the same area that:

- repeat a claim proved at a cheaper level
- break on refactors while behavior stays the same
- restate the implementation, or only check that a mock was called
- prove somebody else's code

Name the claim each one gives up, and let the user decide. Security checks and regression tests for real bugs need a replacement before they go.

Use coverage to find untested risk, not as a target.

## Reporting

Keep it to a line or two: what is now proved, at which level, and what is left untested on purpose.
