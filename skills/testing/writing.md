# Writing a test

- **Through the public interface**, asserting on results and state. It should survive a refactor that keeps behavior.
- **Expected values are literals** from the spec or a worked example, not recomputed the way the code computes them.
- **Straight-line and self-contained**: the values that matter are visible in the test, even if that repeats a line or two.
- **One behavior per unit test**, with a name that states it, and a failure message that shows expected and actual.
- **Hermetic**: it passes with the network cable pulled. Control the clock, randomness, ports and temporary folders. Wait for a condition with a deadline, never for a fixed time.
- **Real code first**, then a fake, then a stub. Keep mocks that check calls for when the call is itself the behavior, such as "sends one email". Needing several doubles means the design or the level is wrong.

For a remote service, test our side: the request we build, how we handle its replies (success, refusal, timeout, garbage), and whether we allow the connection. Fake the service at the network edge. If a fake could drift from the real API, check that in a separate scheduled job that does not block merges.
