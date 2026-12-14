---
name: garmin-data-sync
description: Use the Go v2 garmin-data-sync CLI for Garmin Connect sync, backfill, optional browser-based training analytics, local field audits, FIT recovery, or offline export to SQLite, CSV, JSON, GPX or TCX. Use when the user asks to refresh Garmin data or retrieve advanced metrics. Does not interpret training performance.
---

# Garmin data sync

Resolve the installed executable and confirm `--version` reports v2. Prefer the configured absolute executable and database paths. The default DB is relative to the working directory. Before syncing, identify the intended v2 DB and pass `--database PATH` explicitly. Keep different accounts separate. Never repoint an old job at a v2 database without a migration request.

## Choose the operation

- For ordinary sync run `garmin-data-sync --database PATH sync --profile all`. This covers activities, health and sleep. Select only the requested profile when narrower. Use `cycle` only for explicit menstrual or pregnancy tracking requests.
- For a completed workout run one activities sync. Deduplicate `new_activity_ids` followed by `updated_activity_ids` in returned order. If both arrays are empty, report that result. Never substitute the latest older activity.
- For training readiness, recovery time, training status, acute/chronic load, endurance score, hill score or race predictions, use `advanced sync` separately. This requires a signed-in Garmin Connect browser. In v2.1 the CLI reuses its local Go browser service or starts dedicated Chrome on demand on both platforms. Use `--socket PATH` only for an explicitly configured external service. Do not start a second browserd or assume that an API key authenticates the browser.
- If the user requests both sources, run the commands sequentially against the same account and DB. Check both outcomes independently. For a local inspection use `status` or `audit` without network access. The audit scans Personal API JSON only.
- For date selection, advanced verification, missing credentials, export or failure recovery read [the operation reference](references/operations.md).

Check the exit code and JSON. Summarize dates, counts and any limitations. Avoid exposing keys, browser session data, MFA codes, raw health records or GPS unless specific data is requested. Do not create schedules or publish files as a side effect of syncing.
