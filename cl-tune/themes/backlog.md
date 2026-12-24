# Backlog triage

Goal: close as many issues and PRs as possible without losing anything important. Lean toward closing, since closed items can be reopened. Close nothing before the user approves the list.

For up to about 30 items, review them yourself and show one table with every item and every closing comment instead of examples.

1. **Snapshot.** Fetch all open items with comments and timeline, plus titles of closed ones, in a few bulk GraphQL queries of at most 50 items each. Save them to files so that reviewers need no API calls. Note the time.
2. **Exempt:** items a person touched in the last 7 days (bots don't count, a shared account does), work in progress, security and permissions, money, and promises to customers. One exempt point exempts the whole item. List exempt items that look finished separately.
3. **Review.** Each reviewer reads the whole item and checks it against the current code, commits and closed items. Verdict: fixed, duplicate, stale, out of scope, too small, keep, or needs a decision from the user. "Fixed" needs proof: a commit, a line of code or a state you checked. If the proof is on a machine or service you can't see, ask. Keep real bugs that affect users and findings recorded nowhere else.
4. **Refute.** A second agent tries to save each item marked for closing. The item a duplicate points to must stay open. If closing would lose a fact, name the sentence and the open item to copy it to first; the user approves both together. Search the repository for the item's number, so that no code or doc points to a closed item.
5. **Show the user** the totals, 20 examples starting with those you are least sure about, three sample comments, and the full list with links. Then wait for approval of specific items.
6. **Close.** Right before each one, check again: still open, no new activity since the snapshot, still not exempt. Skip it otherwise. Leave a short reason, and say that this was an automated pass and that you will reopen it if it was wrong.

With the proposal, name up to 10 open items to look at first, and why.
