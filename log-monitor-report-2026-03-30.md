# ⚠️ [P1 WARNING] Production Log Monitor Data Source Unavailable

- Date: 2026-03-30
- Run timestamp: 2026-03-30T01:02:00+0000

## Summary
- Total request count: N/A (OpenSearch query failed)
- 5xx error count: N/A
- 5xx error percentage: N/A
- Trend vs yesterday: Unavailable (current run has no queryable metrics)

## Top 5 error endpoints
1. N/A
2. N/A
3. N/A
4. N/A
5. N/A

## Query execution details
- Expected indexes:
  - `ebd-log-prod-back-2026.03.30`
  - `ebd-log-prod-back-2026.03.29`
- Query A (5xx count + status breakdown): not executed
- Query B (top error endpoints): not executed
- Query C (all status distribution today): not executed
- Error:
  - `OpenSearch MCP unavailable: Server "opensearch" not found`
- Notes:
  - Fallback wildcard query (`ebd-log-prod-back-*`) applies to index-not-found cases.
  - This run failed earlier at MCP server discovery stage, so no OpenSearch search request could be sent.

## Recommended actions
- Verify Cursor MCP server configuration includes `opensearch` and is reachable.
- Re-run monitor after MCP recovery to restore trend continuity.

_Automated report by Cursor Log Monitor_
