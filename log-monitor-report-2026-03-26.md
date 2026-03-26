⚠️ [P1 WARNING] 生产日志监控数据采集失败

- Date: 2026-03-26
- Run timestamp: 2026-03-26T01:02:14.816Z
- Total request count: N/A（OpenSearch 查询失败）
- 5xx error count: N/A
- 5xx error percentage: N/A

## OpenSearch 查询状态

执行 Query A / B / C 失败，错误详情如下：

- `ListMcpResources(server="opensearch")` 返回：`Server "opensearch" not found`
- 由于 `opensearch` MCP server 不可用，未能执行以下查询：
  - Query A（5xx 总量与状态分布）
  - Query B（Top 20 错误接口）
  - Query C（今日全量状态分布）

## Top 5 error endpoints

1. N/A（查询失败）
2. N/A（查询失败）
3. N/A（查询失败）
4. N/A（查询失败）
5. N/A（查询失败）

## Trend vs yesterday

- 昨日（Memory）记录：`total_5xx = -1`（同样为查询失败）
- 今日：无法获取 `total_5xx`
- 新增错误端点（首次出现）：无法判断
- 5xx 是否较上次增长超过 200%：无法判断

## Recommended actions

1. 检查并恢复 `opensearch` MCP server 配置（server 名称应可被工具发现）。
2. 校验日志索引访问权限与连接参数，恢复后补跑今日与昨日索引：
   - `ebd-log-prod-back-2026.03.26`
   - `ebd-log-prod-back-2026.03.25`
3. 若索引不存在，按预案回退到 `ebd-log-prod-back-*` 并限定最近 2 天时间范围重查。

_Automated report by Cursor Log Monitor_
