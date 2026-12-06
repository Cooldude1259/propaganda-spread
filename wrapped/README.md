# wrapped

**This is the final Wrapped built in this style.** Everything here was
written by hand — one page, one set of hardcoded numbers, one story per
edition, for one group of people. It covers 11 July to 30 November 2026,
across three servers: The Amazing Digital Circus, Twink SMP, and FF SMP.

It is kept as an archive. The successor is a generated, multi-server
version that builds a wrapped for any guild from aggregated data, rather
than being written by hand each time.

## Files

- `index.html` — the final edition. Self-contained: plain HTML, CSS and
  vanilla JS, no build step, no dependencies. Ten acts covering the whole
  arc from the Minecraft Saturday to FF SMP.
- `names.json` — the ID-to-name lookup accumulated over the project.
  Superseded by the `wrapped_names` table, kept for provenance.

## A note on the data

Message counts come from `wrapped_messages` in Supabase, which recorded
one row per message. It is frozen as of 6 December 2026 (10,230 rows) and
has been aggregated into the v2 schema.

The story deliberately ends at **30 November**. December has a logging
gap from the 1st to the 5th caused by a host outage, and a gap is not the
same thing as a quiet server — a distinction this project got wrong once
and would rather not repeat.
