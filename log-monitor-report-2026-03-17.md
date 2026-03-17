# ⚠️ [P1 WARNING] OpenSearch 查询失败（监控数据不可用）

- Date: 2026-03-17
- Run timestamp (UTC): 2026-03-17T01:08:33Z
- Total request count: N/A（查询失败）
- 5xx error count: N/A（查询失败）
- 5xx error percentage: N/A
- Top 5 error endpoints: N/A（查询失败）
- Trend vs yesterday: 无法计算（上一轮与本轮均未获取到有效计数）

## Error Details

- Query A (5xx count + status breakdown): failed
  - error: `{"all_host_errors": [{"host": "[REDACTED]/", "status_code": null, "error": {"exception": "('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer'))"}}]}`
- Query B (top 20 error endpoints): failed
  - error: `{"all_host_errors": [{"host": "[REDACTED]/", "status_code": null, "error": {"exception": "('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer'))"}}]}`
- Query C (today status distribution): failed
  - error: `{"all_host_errors": [{"host": "[REDACTED]/", "status_code": null, "error": {"exception": "('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer'))"}}]}`

## Notes

- 本次错误为连接重置（Connection reset by peer），非 `index_not_found`，因此未触发 `ebd-log-prod-back-*` 的索引回退查询。
- 建议排查 OpenSearch 集群网络连通性、负载与网关策略。

_Automated report by Cursor Log Monitor_
