# ⚠️ [P1 WARNING] 日志数据源不可用（监控降级）

- Date: 2026-03-18
- Run timestamp (UTC): 2026-03-18T01:03:57Z
- Queried indexes: `ebd-log-prod-back-2026.03.18,ebd-log-prod-back-2026.03.17`

## Summary

- Total request count: N/A（无法从 OpenSearch 获取）
- 5xx error count: N/A
- 5xx error percentage: N/A
- Trend vs yesterday: N/A（缺少可用数据）

## Top 5 error endpoints (5xx)

1. N/A
2. N/A
3. N/A
4. N/A
5. N/A

## Historical comparison

- New error endpoints first seen today: N/A（无法完成比对）
- Spike >200% vs last run: N/A

## Error details

- MCP operation: OpenSearch query execution (Query A/B/C)
- Error: `Server "opensearch" not found`
- Fallback handling:
  - Index wildcard fallback (`ebd-log-prod-back-*` for last 2 days) requires OpenSearch connectivity and could not be attempted because MCP server was unavailable.

## Recommended actions

1. Verify MCP server registration/name for OpenSearch in this environment.
2. Confirm MCP network path and credentials to OpenSearch cluster.
3. Re-run monitor after MCP recovery to restore trend and anomaly detection.

_Automated report by Cursor Log Monitor_
