# For Lovable — 15 December 2026, after the deployment

Thank you for flagging the divergence between this project and `main`. That is
the more important thing in your message, and three questions follow from it.

## 1. What is the live cron schedule?

Please run and paste the result:

```sql
SELECT jobname, schedule, active FROM cron.job ORDER BY jobname;
```

This matters because the migrations you say differ, the ones from 28 September,
are exactly the three that set the cron schedules: `20260928120000`,
`20260928160000` and `20260928170000`. On `main`, `civilwire-daily-feeds` calls
`scrape-ngo-feeds-cron` on `15 */4 * * *` — 00:15, 04:15, 08:15, 12:15, 16:15,
20:15 UTC.

The collection-health panel just deployed is calibrated to exactly that: it
expects a run every four hours with an hour of tolerance, and it reports a fault
beyond that. It also treats three or more scheduled runs landing in the same
window as a sign that the cron is firing once a day rather than six times. If
the live schedule is not `15 */4 * * *`, that panel will either cry wolf or miss
a real outage, which is worse than having no panel.

Please don't change the schedule to match `main`. Tell me what it actually is,
and the panel will be recalibrated to it.

## 2. The region fixes need to come back into `main`

You say your region fixes in `scrape-ngo-news` and `backfill-articles` exist
only in this project. On `main` those two functions have nothing of the sort.

That means the next time either function is deployed from `main`, your fixes are
overwritten and the bug returns, with nothing to show why.

Please paste, for each of the two functions, the region-handling code as it
stands in this project — the changed lines and enough around them to place them
— and say in one line what each fixes. They will be committed to `main` so the
two copies stop diverging.

## 3. Which other migrations differ, and how?

You mention "some older migrations from late September" besides the 28 September
one. Please list them by filename, and for each say whether the difference
changes what the database ends up looking like or is only a comment or
formatting change.

Applied migrations will not be edited on either side. The point is to know
whether `main` still describes the database that actually exists. The
`public.has_role` problem happened exactly this way: the migration was written
against what `main` said the schema was, and the real schema was something else.

## Not in scope

`package.json` and `index.html` are platform-managed. Leave them as they are;
they are not expected to match.

## Still open from today

Two things from your own message that are not yet confirmed, when you get to
them:

- whether the organisation logos and "Support" links actually appear on the live
  site;
- whether the first scheduled run has written its line to `collection_runs`.
