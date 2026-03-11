# ⚠️ [P1 WARNING] Production Log Monitor Report

- Date: 2026-03-11
- Run timestamp (UTC): 2026-03-11T01:02:47Z
- Indices attempted:
  - `ebd-log-prod-back-2026.03.11`
  - `ebd-log-prod-back-2026.03.10`
- Fallback index pattern attempted: `ebd-log-prod-back-*` (last 2 days)

## Summary

OpenSearch MCP query execution failed before data retrieval, so this run cannot compute production error metrics from logs.

## Required Metrics

- Total request count: N/A (query failed)
- 5xx error count: N/A (query failed)
- 5xx error percentage: N/A (query failed)
- Top 5 error endpoints:
  1. N/A
  2. N/A
  3. N/A
  4. N/A
  5. N/A
- Trend vs yesterday: N/A (no valid data in current and previous run)

## Historical Comparison (vs previous run memory)

- New error endpoints appearing for first time: N/A
- Error count increased by more than 200%: N/A
- Previous run snapshot (`2026-03-10`) also had query failure for missing MCP server.

## Query Error Details

- Error type: MCP server unavailable
- Error message: `Server "opensearch" not found`
- Affected queries:
  - Query A (5xx count + status breakdown): failed
  - Query B (Top 20 error endpoints): failed
  - Query C (All-request status distribution): failed
  - Wildcard fallback (`ebd-log-prod-back-*`): not executable due to same MCP server error

## Severity Classification

According to numeric rules, severity cannot be computed without data. This run is marked as **P1 WARNING** because monitoring data is unavailable and manual verification is recommended.

## Recommended Actions

1. Verify MCP server registration/config for `opensearch`.
2. Restore `search_documents` tool access.
3. Re-run this automation after MCP recovery to backfill missed daily metrics.

_Automated report by Cursor Log Monitor_
