# Running costs

Label: `COST WIN`. Goal: pay for less work without users noticing.

1. List every paid service from the code, configuration and environment variable names: hosting, database, AI models, CI, logs, email, monitoring. Read usage where you have access. Ask the user right away, in one message, for the bills and limits you can't see, and go on with the rest.
2. Rank by monthly cost. Without a bill, rank by measured usage and say so.
3. Look for: jobs that run when nobody needs them or keep a database awake, repeated AI calls with the same input, a larger model than the task needs, repeated database trips, large responses, missing caches, noisy logs, previews and environments nobody uses.
4. For each cache or slower schedule, state how old the data can get and who would notice.
5. Changes to a model or prompt need a quality comparison on real cases. If that costs money, propose it with the price.

Give each win in money per month with the calculation. If the price is unknown, give the usage saved.
