# ⚠️ [P1 WARNING] OpenSearch 数据源不可用（监控降级）

- Date: 2026-03-20
- Run timestamp: 2026-03-20T01:01:57.308Z
- Index targets:
  - `ebd-log-prod-back-2026.03.20`
  - `ebd-log-prod-back-2026.03.19`

## 核心指标

- Total request count: `N/A`（未能从 OpenSearch 获取）
- 5xx error count: `N/A`
- 5xx percentage: `N/A`

## Top 5 error endpoints

1. N/A
2. N/A
3. N/A
4. N/A
5. N/A

## Trend vs yesterday

- 无法比较（昨日与今日均未成功拉取日志聚合结果）

## 错误详情（MCP）

- `ListMcpResources()` 返回：`No MCP resources found.`
- `ListMcpResources(server="opensearch")` 返回：`Server "opensearch" not found`
- 因 MCP `opensearch` 服务不可用，未能执行 Query A / B / C。
- 本次不属于 “index not found” 场景，故通配符兜底查询（`ebd-log-prod-back-*`）未能实际发起。

## 建议动作

1. 检查 Cursor 环境中的 MCP 配置，确认 `opensearch` server 已注册且可访问。
2. 验证 `search_documents` 工具权限与连接状态（网络、认证、endpoint）。
3. MCP 恢复后立即补跑当日与昨日查询，回填 5xx 与端点趋势分析。

_Automated report by Cursor Log Monitor_
