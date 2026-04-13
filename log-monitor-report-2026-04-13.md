# ⚠️ [P1 WARNING] OpenSearch 查询失败，监控数据降级

- Date: 2026-04-13
- Run timestamp (UTC): 2026-04-13T01:02:00.730Z

## Core Metrics

- Total request count: N/A（Query C 执行失败）
- 5xx error count: N/A（Query A 执行失败）
- 5xx error percentage: N/A

## Top 5 Error Endpoints

当前无法获取（Query B 执行失败）。

## Trend vs Yesterday

- 5xx 趋势：无法计算（今日与昨日 5xx 聚合查询均未成功）
- 新出现错误端点：无法判断
- 是否超过 200% 激增：无法判断

## Error Details

1. MCP 查询失败：`Server "opensearch" not found`
2. 直连 OpenSearch 失败：`curl: (35) Recv failure: Connection reset by peer`
3. 受影响查询：
   - Query A（5xx 总量 + 状态分布 + 4h 趋势）
   - Query B（Top 20 错误端点）
   - Query C（今日全量状态分布）

## Recommended Actions

1. 校验 `opensearch` MCP server 是否已在当前自动化环境注册并可调用 `search_documents`。
2. 检查运行节点到 OpenSearch 的网络连通性（TLS/防火墙/白名单/VPN）。
3. 恢复后优先补跑 2026-04-12 与 2026-04-13 两天的 A/B/C 查询，回填趋势结论。

_Automated report by Cursor Log Monitor_
