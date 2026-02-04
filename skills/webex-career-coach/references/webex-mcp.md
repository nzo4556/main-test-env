# Webex MCP Integration

## Goals
- Automatically pull new transcripts after meetings.
- Keep analysis inputs fresh with minimal manual steps.

## Recommended workflow
1. **Authenticate** using the Webex MCP credentials flow.
2. **List meetings** within a configurable date range (default: last 60-90 days).
3. **Check transcript availability** and skip meetings without transcripts.
4. **Fetch transcripts** and store them with meeting metadata (title, date, participants, meeting ID).
5. **Deduplicate** by meeting ID and transcript last-updated time.
6. **Refresh before analysis** to include the latest meetings.

## Sync configuration checklist
- Date range for initial backfill
- Ongoing cadence (e.g., daily or after each meeting)
- Deduplication rules
- Redaction rules for sensitive data
- Storage location for normalized transcripts

## Failure handling
- If the MCP call fails, fall back to manual transcript upload.
- Log failures with meeting ID and timestamp so retries are targeted.
- Inform the user of any missing transcripts that affect analysis confidence.

