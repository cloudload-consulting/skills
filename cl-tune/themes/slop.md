# Slop audit

Report only: change no code. Fixes are a new request from the user.

1. **Catalog.** Search the web for current examples of what coding agents leave behind and write down the types: tests that can't fail, wrappers that do nothing, comments that repeat the code, support for old formats nobody writes, handling for impossible cases, the same logic written several times, dead code, unused dependencies, docs that contradict the code.
2. **Read everything.** Split all tracked source, test, config and doc files among agents. Each reads its files in full against the catalog and lists them. The lists together must equal the file list; name what was left out, such as generated files.
3. **Defend.** A second agent tries to prove that each finding is needed. Imports are not the only callers: check config, entry points, scripts, workflows, dynamic loading, scheduled jobs, webhooks and outside users. Checks at trust boundaries (user input, webhooks, files, model output, permissions) are not slop.
4. **Merge duplicates** so that each line counts once.

Report per type: places with file and lines, net lines that can go after the replacement, and risk. Then the disputed findings with both arguments. List real bugs separately, each with the action or data that triggers it and the wrong result, traced through the code.
