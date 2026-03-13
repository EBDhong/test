📊 [P2 NOTICE] Production Log Monitor Report

- Date: 2026-03-13
- Run timestamp: 2026-03-13 01:02:11 UTC
- Data window: 2026-03-12 to 2026-03-13

## Summary
- Total request count: N/A (query failed)
- 5xx error count: N/A (query failed)
- 5xx error percentage: N/A
- 404 count: N/A (query failed)
- Top 404 endpoint: N/A (query failed)

## Top 5 error endpoints (5xx)
No endpoint data available due to query failure.

## Trend vs yesterday
- Yesterday total 5xx: -1 (historical snapshot indicates prior run also failed to collect)
- Today total 5xx: -1
- New error endpoints: N/A
- Spike detection (>200%): N/A

## Query Errors
- MCP error: Server "opensearch" not found.
- Attempted queries: A (5xx count/status/timeline), B (top 20 endpoints), C (today status distribution).
- Fallback handling: wildcard index strategy `ebd-log-prod-back-*` for last 2 days could not be attempted because MCP server access failed before query execution.

## Recommended Actions
1. Restore or reconfigure the `opensearch` MCP server binding in the automation environment.
2. Validate index availability:
   - `ebd-log-prod-back-2026.03.12`
   - `ebd-log-prod-back-2026.03.13`
3. Re-run this monitor after MCP connectivity is restored.

_Automated report by Cursor Log Monitor_
