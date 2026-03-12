# ⚠️ [P1 WARNING] 生产日志监控数据采集异常

- Date: 2026-03-12
- Run Timestamp (UTC): 2026-03-12T01:04:03Z

## 监控摘要

- Total request count: N/A（未能从 OpenSearch 读取）
- 5xx error count: N/A
- 5xx percentage: N/A
- Top 5 error endpoints: 无法获取
- Trend vs yesterday: 无法比较（昨日同样采集失败）

## 错误详情（MCP）

执行日志查询阶段失败，无法连接到预期的 OpenSearch MCP 服务：

- Error: `Server "opensearch" not found`
- Impact:
  - Query A（5xx 计数与状态分布）未执行
  - Query B（Top 20 错误接口）未执行
  - Query C（今日全量状态分布）未执行
  - `index not found` 兜底查询（`ebd-log-prod-back-*`）无法触发（因服务不可用）

## 建议动作

1. 校验 Cursor 运行环境中的 MCP 服务配置，确认 `opensearch` 服务名是否正确加载。
2. 验证 `search_documents` 工具权限与可用性。
3. 修复后立即补跑最近 2 天数据（`2026-03-11` 与 `2026-03-12`）以恢复趋势连续性。

_Automated report by Cursor Log Monitor_
