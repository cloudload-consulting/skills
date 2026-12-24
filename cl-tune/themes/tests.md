# Useless and flaky tests

Label: `TEST PURGE`. Goal: a faster suite that catches at least as much as before.

1. **Baseline:** suite time, CI time, and 10 full runs in quiet conditions to find flaky tests. Count how often CI failed in the last 30 days without a fault in the change.
2. **Good tests:** read the failed CI runs and local test failures of the last 30 days. Tests that caught a real mistake stay.
3. **Verdict:** mark every remaining test keep, trim or delete. Candidates can't fail, never call product code, compute the expected value with the code under test, repeat another test or what the types prove, test the framework, or check that a removed feature is gone.
4. **Defense:** a second agent argues for keeping each candidate.
5. **Proof:** for each survivor, break the production code that the test claims to protect. Delete it only if it stays green, or if a named test that you keep goes red for the same break. Repeat the breaks once all deletions are in. Record break and result in the PR, and restore the code.
6. If a test can't fail but guards something important, such as permissions, money or input checks, repair it so that it goes red.

Fix the cause of a flaky test; a retry only hides it. Open one PR with the times before and after, tests deleted, trimmed and repaired, and the proof for each. If CI time did not drop, name what holds it up and suggest the CI theme as the next step.
