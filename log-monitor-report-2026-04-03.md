# ⚠️ [P1 WARNING] OpenSearch 数据源不可用（无法完成 5xx 分析）

- Date: 2026-04-03
- Run timestamp (UTC): 2026-04-03T01:02:11Z
- Queried indexes (planned):
  - today: `ebd-log-prod-back-2026.04.03`
  - yesterday: `ebd-log-prod-back-2026.04.02`

## Summary
- Total request count: N/A（查询失败）
- 5xx error count: N/A
- 5xx percentage: N/A
- Top 5 error endpoints: N/A
- Trend vs yesterday: 无法计算（连续两次运行均未成功获取 OpenSearch 数据）

## Error details
- OpenSearch MCP error: `Server "opensearch" not found`
- Query execution:
  - Query A (5xx count + status breakdown): failed (MCP unavailable)
  - Query B (top 20 error endpoints): failed (MCP unavailable)
  - Query C (all-status distribution today): failed (MCP unavailable)
- Index fallback logic:
  - Fallback to `ebd-log-prod-back-*` for last 2 days is only applicable when index-not-found is returned by OpenSearch.
  - Current failure is MCP server unavailable before query execution; fallback query could not be attempted.

## Recommended actions
1. 恢复/检查 Cursor MCP 中 `opensearch` 服务注册状态与凭据。
2. 手动执行同等查询验证索引连通性后，再触发一次监控任务补数。
3. 若连续失败，升级为监控链路故障告警（数据盲区风险）。

_Automated report by Cursor Log Monitor_
