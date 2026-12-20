# A test fails or flakes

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
