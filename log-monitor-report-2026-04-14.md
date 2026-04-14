⚠️ [P1 WARNING] 生产日志采集异常（OpenSearch 不可达）

- Date: 2026-04-14
- Run timestamp (UTC): 2026-04-14T01:03:21Z
- Total request count: N/A（查询失败）
- 5xx error count: N/A（查询失败）
- 5xx percentage: N/A（查询失败）
- Top 5 error endpoints: N/A（查询失败）
- Trend vs yesterday: N/A（缺少可用统计）

## Query Execution Status

- Query A (5xx count + status breakdown): failed
- Query B (top 20 error endpoints): failed
- Query C (today status distribution): failed
- Fallback (`ebd-log-prod-back-*` for last 2 days): not applied（未收到 index-not-found，属于传输层失败）

## Error Details

- MCP error: `Server "opensearch" not found`
- Direct connectivity error: `[REDACTED_OPENSEARCH_ENDPOINT]` TLS handshake reset by peer (`[Errno 104] Connection reset by peer`)
- Impact: 无法获取今日/昨日请求量、5xx 分布与错误端点排行，无法执行有效异常分级与趋势分析。

## Recommended Actions

1. 检查 Cursor 运行环境中 MCP server `opensearch` 的注册与健康状态。
2. 从执行环境到 OpenSearch 入口（`[REDACTED_OPENSEARCH_ENDPOINT]`）执行网络连通性与 TLS 证书链排查。
3. 恢复后立即重跑本任务，补齐 2026-04-14 的统计并复核是否存在 5xx 激增。

_Automated report by Cursor Log Monitor_
