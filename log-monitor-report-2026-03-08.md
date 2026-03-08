# ⚠️ [P1 WARNING] 日志数据源异常（无法完成5xx统计）

- Date: 2026-03-08
- Run timestamp (UTC): 2026-03-08T13:46:39Z
- Target indices: `ebd-log-prod-back-2026.03.08,ebd-log-prod-back-2026.03.07`

## Summary

- Total request count: N/A（查询失败）
- 5xx error count: N/A
- 5xx percentage: N/A
- Top 5 error endpoints: N/A（未获取到有效聚合结果）
- Trend vs yesterday: 无法比较（缺少有效历史与当日查询结果）

## Error Details

1. MCP query path failed:
   - `ListMcpResources(server="opensearch")` returned:
   - `Server "opensearch" not found`
2. Fallback direct OpenSearch query failed (using injected secrets):
   - Connectivity error: `Recv failure: Connection reset by peer`
   - Python probe error: `[Errno 104] Connection reset by peer`

## Query Templates Attempted

- Query A: 5xx count + status breakdown (`wildcard status.keyword = "5*"`)
- Query B: Top 20 error endpoints
- Query C: Today status distribution (all requests)

## Recommended Actions

1. 恢复/修复 MCP `opensearch` server 注册与可用性（优先）。
2. 检查 OpenSearch 网络连通性（安全组、白名单、TLS/代理配置）。
3. 在下一次调度前执行一次手动连通性验证，确保可返回 A/B/C 聚合结果。

_Automated report by Cursor Log Monitor_
