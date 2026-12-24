# Slow agent work

Label: `AGENT TIME WIN`. Goal: agents spend less time waiting for tools and block each other less.

1. In the repository, run the skill's `scripts/tool-times` by its absolute path. It adds up tool time per command from the Claude Code and Codex transcripts of this repository on this machine. Open no transcripts of other projects. Claude Code deletes transcripts after `cleanupPeriodDays`, 30 by default; if there is little or no history, say so, suggest a longer period and go on with steps 3 to 5. Sessions from deleted worktrees count only if you pass their folders.
2. Open the transcript lines behind the biggest totals and outliers. Sort the time into: the command itself, polling and sleeps, waiting for a person (approvals, secrets, questions), waiting for subagents, waiting for a busy machine, and failed calls that were repeated. Only the first is fixed by a faster command.
3. Set up a fresh worktree by following the agent instructions word for word, and note every step that is missing, fails or misleads. Then measure the commands agents run most (checks, single tests, build, install, starting the app), cold and warm.
4. Look for wins in this order: a narrower command that answers the same question, a cache that is configured but not used, setup that every worktree repeats, a blocking wait in place of polling, and a missing line in the agent instructions that sent several sessions the wrong way.
5. Check whether several worktrees can run the app side by side: ports, env files, database. An agent that can't start the app can't check its work.

Judge compute the same way: record load and memory while agents work before you propose a bigger machine.
