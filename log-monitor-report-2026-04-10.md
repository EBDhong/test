⚠️ [P1 WARNING] Production log query unavailable

- Date: 2026-04-10
- Run timestamp: 2026-04-10T01:02:59.060Z
- Total request count: N/A (OpenSearch query failed)
- 5xx error count: N/A
- 5xx percentage: N/A

## Top 5 error endpoints
No endpoint statistics available because Query A/B/C were not executed successfully.

## Trend vs yesterday
- Comparison baseline date: 2026-04-09
- New error endpoints appearing for the first time: unknown (no query data)
- Error spike >200%: unknown
- Error spike >500%: unknown

## Query error details
- OpenSearch MCP error: `Server "opensearch" not found`
- Resource discovery result: `No MCP resources found`
- Fallback index query (`ebd-log-prod-back-*` for last 2 days): not attempted because MCP server itself is unavailable (not an index-not-found scenario).

## Recommended actions
1. Verify MCP server registration and name for OpenSearch in this automation runtime.
2. Restore `search_documents` tool connectivity, then rerun Query A/B/C immediately.
3. After connectivity recovery, backfill missed 2026-04-09 and 2026-04-10 windows to validate whether hidden 5xx spikes occurred.

_Automated report by Cursor Log Monitor_
