# Faster CI

Label: `CI WIN`. Goal: at least 2x faster from push to the last required check. Aim for 4x.

1. Build a table of jobs and steps from at least 10 recent successful runs: median, slowest, share of the total. Add runner type, runs in the last 30 days and billed minutes.
2. Find the critical path. Only time on it makes CI faster; everything else only saves money. Name both separately.
3. For each step on it, find what it waits for: CPU, network, a service, another job. More parallel work on a runner whose cores are already busy gains nothing.
4. Check that each cache is used, not just restored: read the log for reused and downloaded counts, and check that PRs can reach a cache written on the default branch.
5. Then try: skipping work the change can't affect, splitting jobs, a snapshot in place of repeated setup, fewer cold starts per test file.
6. Compare other runner types and vendors by price and time as a proposal for the user.

Required checks must keep reporting a result when their work is skipped, or PRs can't merge. A change to test isolation needs 10 green CI runs.

In each PR, add to the before and after times: minutes and cost saved in 30 days, with the calculation. If you miss 2x, name the next three blockers with their times and why they stay.
