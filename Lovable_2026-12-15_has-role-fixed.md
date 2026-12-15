# For Lovable — 15 December 2026

`main` now carries the fix (PR #41).

## What was wrong

The staff-read policy on `collection_runs` called `public.has_role`. The July
hardening migration `20260708124017` had recreated that function inside the
`private` schema, moved every policy in the database onto it, and then dropped
the public one. So the migration asked Postgres for a function deleted five
months earlier, and you were right to reject it.

It now calls:

```sql
USING (
  private.has_role(auth.uid(), 'admin'::public.app_role)
  OR private.has_role(auth.uid(), 'editor'::public.app_role)
);
```

This matches the eleven other calls in `20260708124017`, cast included.

Checked alongside it: this was the only call of its kind in either migration;
`20261214090000` creates no policies at all, it only adds columns to
`wire_sources`, which already has its own; and no code under `src/` or
`supabase/functions/` references `has_role`.

## Please go ahead, in your order

1. Apply both migrations exactly as written — `20261014090000`, then
   `20261214090000`.
2. Update the app's description of the database, which clears the preview
   errors in `CollectionHealth.tsx`, `useSourcePresentation.ts` and
   `WireSources.tsx`.
3. Redeploy `scrape-ngo-feeds` and `scrape-ngo-feeds-cron`.
4. Republish the site.

## Two things to leave alone

**Keep the migration files as they are on `main`.** Please don't edit this
project's copy of them, even to fix something: the two copies would diverge and
the next pull would bring the problem back. If something else in them is wrong,
say what it is and it will be fixed on `main`.

**Please don't add an insert policy on `collection_runs`.** The absence is
deliberate, not an oversight. The edge functions write to that table as
`service_role`, which bypasses RLS; an insert policy would give a signed-in
browser session a way to forge a collection run, which is exactly what the table
exists to make impossible.
