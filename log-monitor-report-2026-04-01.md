⚠️ [P1 WARNING] 监控数据源不可用（OpenSearch MCP）

- Date: 2026-04-01
- Run Timestamp (UTC): 2026-04-01T01:03:11Z

## Overview
- Total request count: N/A（无法从 OpenSearch 获取）
- 5xx error count: N/A
- 5xx error percentage: N/A

## Top 5 Error Endpoints
1. N/A
2. N/A
3. N/A
4. N/A
5. N/A

## Trend vs Yesterday
- Trend status: Unknown（缺少可用查询结果）
- New error endpoints: Unknown
- Sudden spike (>200%): Unknown

## Query Execution / Error Details
- Expected indices:
  - ebd-log-prod-back-2026.04.01
  - ebd-log-prod-back-2026.03.31
- Required query behavior:
  - 5xx filter uses `status.keyword` wildcard `"5*"`
- Failure:
  - OpenSearch MCP unavailable: `Server "opensearch" not found`
  - Query A/B/C not executed
- Fallback note:
  - Index-not-found fallback (`ebd-log-prod-back-*` for last 2 days) could not be attempted because MCP server itself was unavailable.

## Recommended Actions
1. 恢复/检查 `opensearch` MCP server 注册与连通性。
2. 修复后立即重跑本监控任务，补齐 A/B/C 查询数据。
3. 若仍失败，检查 OpenSearch 集群权限与索引可见性。

_Automated report by Cursor Log Monitor_
