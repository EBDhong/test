⚠️ [P1 WARNING] 生产日志监控执行异常（数据源不可用）

- Date: 2026-04-08
- Run timestamp: 2026-04-08T01:02:32.072Z
- Target indices:
  - ebd-log-prod-back-2026.04.08
  - ebd-log-prod-back-2026.04.07

## 查询执行状态

本次未能执行 Query A / Query B / Query C，原因如下：

- OpenSearch MCP error: `Server "opensearch" not found`
- Additional detail: `No MCP resources found`

根据错误处理要求，已记录错误并继续产出报告（未静默失败）。

## 关键指标

- Total request count: N/A（查询失败）
- 5xx error count: N/A（查询失败）
- 5xx error percentage: N/A（查询失败）
- 404 count: N/A（查询失败）

## Top 5 错误端点

当前不可用（查询失败，未获取聚合结果）。

## 与昨日趋势对比

- 趋势结论：unknown（连续两次均无法连接 OpenSearch MCP）
- 新出现错误端点：unknown
- 5xx 是否 >200% 突增：unknown

## 建议动作

1. 立即检查 Cursor 运行环境中的 MCP 服务注册状态，确认 `opensearch` 服务是否启用。
2. 校验 `search_documents` 工具是否对当前 automation 可见。
3. 服务恢复后补跑以下查询：
   - Query A：5xx 总量、状态拆分、4h 趋势
   - Query B：Top 20 错误端点
   - Query C：今日全量状态分布

_Automated report by Cursor Log Monitor_
