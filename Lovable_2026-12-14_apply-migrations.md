# For Lovable — 14 December 2026

Please pull `main` (currently at commit `7ee6c00`) and do three things.

## 1. Apply the two pending migrations

In this order:

1. `supabase/migrations/20261014090000_the_wire_records_whether_it_collected.sql`
2. `supabase/migrations/20261214090000_an_organisation_has_a_face_and_a_way_to_be_paid.sql`

**What the first one does.** It adds `last_outcome` and `last_item_count` to
`wire_sources`, and creates a `collection_runs` table that records each sweep:
when it started and finished, whether it was the cron or a manual run, how many
sources were attempted, how many items were inserted, and which sources failed.
It also adds a `wire_last_collected()` function, granted to `anon` and
`authenticated`.

Note on RLS: `collection_runs` has a staff-read policy and **deliberately no
insert policy**. The edge functions write to it as `service_role`, which bypasses
RLS. An insert policy would let a browser session forge a collection run, so
please do not add one.

**What the second one does.** It adds `logo_url`, `donation_url` and
`donation_checked_at` to `wire_sources`, with CHECK constraints requiring
`https://` and rejecting trackers and link shorteners on the donation URL, plus a
covering index.

## 2. Redeploy two edge functions

Both changed in the same commits and need to be redeployed for the collection log
to be written at all:

- `scrape-ngo-feeds`
- `scrape-ngo-feeds-cron`

## 3. Redeploy the site

## Why it matters

Without the migrations the feed still works — the query fails and the components
fall back — but the organisation logos and the "Support" links will not appear,
and nothing will be recorded about whether collection ran.

Please confirm when all three are done.
