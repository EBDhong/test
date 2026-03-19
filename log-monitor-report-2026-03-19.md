# 📊 [P2 NOTICE] 生产日志巡检报告（数据采集异常）

- Date: 2026-03-19
- Run Timestamp: 2026-03-19T01:02:10.085Z

## 概览
- Total request count: N/A（OpenSearch 查询失败）
- 5xx error count: N/A
- 5xx percentage: N/A

## Top 5 error endpoints
当前无法获取（Query B 查询失败）

## Trend vs yesterday
- 昨日（2026-03-18）同样为数据采集失败（`total_5xx = -1`）。
- 新增错误端点：无法判断（无可用端点数据）。
- 5xx 是否较上次增长 >200%：无法判断（本次与上次均无有效 5xx 计数）。

## OpenSearch 错误详情
1. MCP 资源发现失败：`No MCP resources found`
2. MCP server 不存在：`Server "opensearch" not found`
3. Query A 请求异常：`('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer'))`
4. Query B 请求异常：`('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer'))`
5. Query C 请求异常：`('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer'))`
6. 连通性检查：`HTTP 80 reachable but 301 to HTTPS; HTTPS 443 TLS handshake reset by peer`

## 说明
- 已按要求构造并尝试执行 Query A / Query B / Query C。
- 因 OpenSearch MCP 与网络连通性问题，本次无法产出可靠状态分布与端点聚合数据。

_Automated report by Cursor Log Monitor_
