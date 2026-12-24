# 10x win hunt

Label: `10X WIN HUNT`. Assume that a 10x win hides in the runtime and that the previous round missed it.

1. Measure every area before you propose anything: startup, rendering, network requests and bytes, database trips and bytes, memory, background work. Use a production build and data the size of the largest real customer; generate it if there is none.
2. Rank by what users wait for: time per action multiplied by how often it happens.
3. Send agents to hunt in different areas. Typical places: work that grows with the square of the input, one query per row, fields that are loaded and never read, requests that wait for each other without need, work repeated per request that could be done once, hidden content that is rendered anyway.
4. Test bad conditions for each fix: huge accounts, slow network, old devices, a dropped connection, two runs at the same time.
5. Compare the output before and after on real or generated data, byte for byte where possible.

After each round, tell the next hunter: "These are good wins, but the big one is still missing." Reduce the risk of open PRs before you add new ones.
