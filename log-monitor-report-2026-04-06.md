# ⚠️ [P1 WARNING] Production log source unavailable

- Date: 2026-04-06
- Run timestamp (UTC): 2026-04-06T01:00:08.676Z

## Metrics Summary
- Total request count: N/A (OpenSearch query failed)
- 5xx error count: N/A
- 5xx error percentage: N/A
- 404 count: N/A

## Top 5 Error Endpoints (5xx)
1. N/A
2. N/A
3. N/A
4. N/A
5. N/A

## Trend vs Yesterday
- Trend: unavailable (Query A/B/C not executed successfully)
- New error endpoints appearing for the first time: unknown
- Error count increased by more than 200%: unknown

## Query Execution Details
- Expected indices:
  - ebd-log-prod-back-2026.04.06
  - ebd-log-prod-back-2026.04.05
- Query A status: failed before execution
- Query B status: failed before execution
- Query C status: failed before execution
- Error detail:
  - OpenSearch MCP unavailable: Server "opensearch" not found
- Fallback handling:
  - Wildcard fallback (`ebd-log-prod-back-*`) was not attempted because the failure occurred at MCP server discovery stage, not at index resolution stage.

## Recommended Actions
1. Verify MCP server registration and runtime health for `opensearch`.
2. Re-run this monitor after MCP connectivity is restored.
3. If this issue persists, add a secondary data path (direct OpenSearch endpoint health probe) for failover alerting.

_Automated report by Cursor Log Monitor_
