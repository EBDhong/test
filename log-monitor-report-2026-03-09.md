# ⚠️ [P1 WARNING] 日志查询通道异常（无法完成生产错误分析）

- Date: 2026-03-09
- Run timestamp: 2026-03-09T01:02:01.480Z

## Summary

- Total request count: N/A（查询失败）
- 5xx error count: N/A（查询失败）
- 5xx percentage: N/A（查询失败）
- Top 5 error endpoints: 无法获取
- Trend vs yesterday: 昨日与今日均未拿到有效统计（昨日记录 total_5xx = -1）

## Error Details

在执行 Step 1（Query A/B/C）时，MCP 调用失败：

- `ListMcpResources(server="opensearch")` 返回：`Server "opensearch" not found`
- 因 MCP `opensearch` 服务不可用，无法调用 `search_documents`
- 按规则已继续产出报告，未静默失败

## Recommended Actions

1. 检查 Cursor MCP 配置，确认 `opensearch` 服务已注册并处于可用状态。
2. 验证 `search_documents` 工具权限与网络连通性（OpenSearch endpoint / credentials）。
3. 恢复后补跑以下索引：
   - `ebd-log-prod-back-2026.03.09`
   - `ebd-log-prod-back-2026.03.08`
   - 若索引不存在，回退 `ebd-log-prod-back-*` 并限制近 2 天时间范围。

_Automated report by Cursor Log Monitor_
