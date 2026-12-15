# Go v2 operations

Append these subcommands to `garmin-data-sync --database PATH`. Use an absolute path and quote paths containing spaces.

## Dates and verification

- `sync --profile activities --days 1` covers today. Without a date, the initial range includes today and the preceding 30 days. Subsequent calls repeat the previous successful date and the day before it.
- `backfill --profile health --from YYYY-MM-DD --to YYYY-MM-DD` and `advanced backfill --from YYYY-MM-DD --to YYYY-MM-DD` use inclusive dates. Use the default integrated browser on both platforms. Explicit ranges do not move routine checkpoints.
- `advanced sync --days 1` fetches only browser analytics. Its records object counts days per dataset. A successful request can contain no measurements. Inspect `advanced_daily` by day for coverage. The daily readiness row follows Garmin response order for compatibility. For a particular time or a post-workout context, inspect `advanced_readiness.timestamp_local` and `input_context` instead. Do not infer that a daily measurement belongs to a specific activity.
- For parity checks use read-only connections, align calendar dates, compare populated fields and report missing values separately. Never replace a missing score with zero or carry it forward. A field missing from `audit` is absent in the observed JSON sample only.

## Failures

Failed sync transactions roll back. Do not advance a cursor manually. Correct the cause and retry the affected range. For a busy database wait for the existing writer. For rate limiting stop repeated retries. For API authentication errors have the user run `config set-api-key` in their own terminal. Never request keys in chat. For a dedicated Chrome session use `advanced login` with the user present. Ask the user to select Stay signed in, complete verification, then quit the dedicated Chrome after the dashboard loads (macOS Command-Q, Windows Exit). The CLI reopens the profile to verify the saved session. Check `browser status` for a running service. If the service owns the profile and requires login, arrange to stop it before manual login and restore its previous mode afterwards with user approval. If unavailable the default advanced commands can run on demand. Stop on verification challenges and ask the user to finish in visible Chrome. Manage a persistent service only when requested with `browser start`, `browser status` and `browser stop`. Never reconcile an uncertain request until the owner has verified the upstream outcome. External legacy browserd sessions use their own login flow. Stop on account mismatch.

## FIT and export

Use `fit sync --activity-id ID` for an explicit download and `fit rebuild --activity-id ID` for offline reprocessing. For incompatible FIT data, `--no-trackpoints` saves the ZIP or `--no-files` skips the download. Report any omitted data.

Use `export json --output NEW_DIR` or `export csv --output NEW_DIR` for offline table export. They include any previously stored cycle and advanced data. For one activity use `export fit|gpx|tcx --activity-id ID --output NEW_DIR` with one format. FIT exports the original ZIP. GPX and TCX require timed GPS points, and TCX also needs supported lap and sport metadata.
