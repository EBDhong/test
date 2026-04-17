⚠️ [P1 WARNING] 生产日志查询异常（无法完成5xx健康评估）

- 日期: 2026-04-17
- 运行时间: 2026-04-17T01:00:07.722Z
- 总请求数: N/A（查询失败）
- 5xx 错误数: N/A（查询失败）
- 5xx 占比: N/A（查询失败）
- Top 5 错误端点: 无法获取（查询失败）
- 与昨日趋势对比: unknown（当前与上一轮均未成功获取可比数据）

## 查询执行结果
- Query A（5xx总量/状态分布/4小时趋势）: 失败
- Query B（Top20错误端点）: 失败
- Query C（今日全量状态分布）: 失败

## 错误详情
- 类型: `mcp_server_not_found`
- 信息: `Server "opensearch" not found`
- 根因:
  - `No MCP resources found and target server is unavailable in this runtime`

## 建议动作
1. 核查 Cursor Automation 运行时是否已挂载 `opensearch` MCP server。
2. 确认 `search_documents` 工具在该 server 下可用，且具备访问 `ebd-log-prod-back-*` 索引权限。
3. 恢复后立即重跑本任务，补齐 2026-04-17 与 2026-04-16 的 5xx 趋势与端点异常分析。

_Automated report by Cursor Log Monitor_
