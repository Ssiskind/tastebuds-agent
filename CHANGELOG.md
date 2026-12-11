# Changelog

## 2026-12-10 — Identity: changed taste is no longer lost

The server is now the only authority on ingestion identity, and the
five `tastebuds-ingest-*` skills plus `docs/ingest-mapping.md` / `.json`
say so. Every payload carries `source_item_id` (plus
`source_item_aliases` when another form is held); local state is
id + action + fingerprint, not a bag of seen ids; new **or
fingerprint-changed** items are always submitted, and the server
drafts exactly one of `new` / `changed` / `transition` / `conflict`
(or silence). New things arrive in **bundles**; changes are cards,
one decision each. Adopting a transition takes the catalog/source
title, title only, rename anytime. A dismissed thing resubmitted
unchanged stays silent; materially changed, you are asked once,
labeled. Retractions happen only through a member-opted-in
`full_snapshot` on a genuinely complete export — never automatically.
`creators` ("Favorite channels & creators") is a real question now:
adopted YouTube subscriptions live in the house TV's Channels group.

**Refresh your installed scheduled jobs:** cron briefs installed
before today still say "dedupe against `seen_ids`" in your own
scheduler. The updated skill text wins when read, but please refresh
those briefs from the skill so a familiar id with a changed rating
is resubmitted instead of skipped.
