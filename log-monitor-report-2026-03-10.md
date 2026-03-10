# ⚠️ [P1 WARNING] 日志数据源不可用（生产日志巡检）

- Date: 2026-03-10
- Run Timestamp (UTC): 2026-03-10T01:01:02.851Z
- Queried Indices (planned): `ebd-log-prod-back-2026.03.10,ebd-log-prod-back-2026.03.09`

## Core Metrics

- Total request count: N/A（无法从 OpenSearch 获取）
- 5xx error count: N/A（采集失败）
- 5xx error percentage: N/A

## Top 5 Error Endpoints

无（采集失败，未返回端点聚合结果）

## Trend vs Yesterday

- Yesterday snapshot (`2026-03-09`): `total_5xx = -1`（同样为查询失败状态）
- Current run (`2026-03-10`): `total_5xx = -1`
- 结论：无法计算环比增长、无法判断“新出现错误端点”与“>200% 激增”。

## OpenSearch Query Error Details

执行 Query A / B / C 前即失败：

- Error: `MCP server 'opensearch' not found`
- Impact: 无法执行 `search_documents`，因此无法获取 5xx 数量、状态分布与错误端点聚合。

## Recommended Actions

1. 立即检查 Cursor Automation 的 MCP 配置，确认 `opensearch` server 已启用且可被当前任务访问。
2. 校验 `search_documents` 工具权限与网络连通性（VPC / SG / endpoint policy）。
3. 修复后立刻重跑本任务，补齐 2026-03-10 的真实错误基线。

_Automated report by Cursor Log Monitor_
