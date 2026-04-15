# ⚠️ [P1 WARNING] 生产日志监控报告

- Date: 2026-04-15
- Run Timestamp (UTC): 2026-04-15T01:04:17Z

## 概览
- Total request count: N/A（数据源不可用）
- 5xx error count: N/A
- 5xx error percentage: N/A
- Top 5 error endpoints: 无（未获取到可用聚合结果）

## 趋势（vs yesterday）
- Yesterday summary date: 2026-04-14
- Trend vs yesterday: 无法比较（昨日与今日均未成功拉取 OpenSearch 数据）
- New error endpoints: 无法判定
- Spike > 200%: 无法判定
- Spike > 500%: 无法判定

## 错误详情
- OpenSearch MCP query failed.
- Error:
  - Server "opensearch" not found（`list_mcp_resources` 返回）
  - `search_documents` tool not available in current MCP toolchain
- Fallback handling:
  - 未触发 index-not-found 分支（在索引查询前即发生 MCP 可用性错误）
  - 因数据源不可访问，Query A / Query B / Query C 均未执行

## 建议动作
1. 检查 Cursor 运行环境中 `opensearch` MCP server 是否已正确挂载并命名为 `opensearch`。
2. 确认 MCP tool 列表中存在 `search_documents`，并验证访问权限。
3. 恢复后优先补跑最近 48 小时查询（含 `ebd-log-prod-back-*` 兜底）。

_Automated report by Cursor Log Monitor_
