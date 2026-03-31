📊 [P2 NOTICE] 生产日志监控报告（数据采集异常）

- Date: 2026-03-31
- Run Timestamp (UTC): 2026-03-31T01:01:07.567Z
- Severity: P2

## 总览
- Total request count: N/A（OpenSearch 查询失败）
- 5xx error count: N/A
- 5xx percentage: N/A

## Top 5 error endpoints
无（Query B 未执行，因 OpenSearch MCP 不可用）

## Trend vs yesterday
- Yesterday (2026-03-30) total_5xx: -1（历史数据同样采集失败）
- 当前运行与昨日均无法完成查询，无法计算 5xx 环比趋势与激增比例
- New error endpoints appearing for the first time: unknown
- Error count increased by >200%: unknown

## Error Details
- OpenSearch MCP error: `Server "opensearch" not found`
- 预期查询索引：
  - today: `ebd-log-prod-back-2026.03.31`
  - yesterday: `ebd-log-prod-back-2026.03.30`
- 预期执行查询：
  - Query A: 5xx 总量 + status 分布（`status.keyword: "5*"`）
  - Query B: Top 20 错误端点（`status.keyword: "5*"`）
  - Query C: 全量状态码分布（today only）
- 回退逻辑：未能进入 index-not-found 分支（在索引查询前即 MCP 服务不可达）

## Recommended Actions
1. 检查 Cursor 环境中 `opensearch` MCP server 是否已正确配置并可见。
2. 恢复后重跑本任务，补齐 2026-03-31 与 2026-03-30 的日志统计。
3. 若 MCP 持续不可用，临时切换到备用查询通道（例如直连 OpenSearch API）。

_Automated report by Cursor Log Monitor_
