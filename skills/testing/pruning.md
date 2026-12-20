# Pruning tests

While working on tests, propose deleting any in the same area that:

- repeat a claim proved at a cheaper level
- break on refactors while behavior stays the same
- restate the implementation, or only check that a mock was called
- prove somebody else's code

Name the claim each one gives up, and let the user decide. Security checks and regression tests for real bugs need a replacement before they go.

Use coverage to find untested risk, not as a target.
