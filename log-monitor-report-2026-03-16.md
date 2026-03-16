# ⚠️ [P1 WARNING] 生产日志监控报告（监控链路异常）

- 日期: 2026-03-16
- 运行时间(UTC): 2026-03-16T01:02:48.093Z
- 查询索引: `ebd-log-prod-back-2026.03.16`, `ebd-log-prod-back-2026.03.15`

## 核心指标

- 总请求数: N/A（Query C 失败）
- 5xx 错误数: N/A（Query A 失败）
- 5xx 占比: N/A

## Top 5 错误端点

当前无法统计（Query B 失败，未返回可用聚合数据）。

## 趋势对比（vs yesterday）

- 与昨日趋势: 无法计算（当前与历史运行均存在 OpenSearch 连接失败）
- 新出现错误端点: 无法判断
- 是否出现 >200% 激增: 无法判断

## 错误详情（按规则记录，不静默失败）

- Query A 失败:
  - `[REDACTED] verify=False -> ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer')) ; [REDACTED] verify=False -> ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer')) ; [REDACTED] verify=True -> ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer')) ; [REDACTED] verify=False -> ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer')) ; [REDACTED] verify=False -> ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer')) ; [REDACTED] verify=True -> ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer')) ; http://logs.ebdplus.com verify=False -> ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer')) ; http://logs.ebdplus.com verify=False -> ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer'))`
- Query B 失败:
  - `[REDACTED] verify=False -> ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer')) ; [REDACTED] verify=False -> ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer')) ; [REDACTED] verify=True -> ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer')) ; [REDACTED] verify=False -> ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer')) ; [REDACTED] verify=False -> ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer')) ; [REDACTED] verify=True -> ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer')) ; http://logs.ebdplus.com verify=False -> ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer')) ; http://logs.ebdplus.com verify=False -> ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer'))`
- Query C 失败:
  - `[REDACTED] verify=False -> ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer')) ; [REDACTED] verify=False -> ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer')) ; [REDACTED] verify=True -> ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer')) ; [REDACTED] verify=False -> ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer')) ; [REDACTED] verify=False -> ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer')) ; [REDACTED] verify=True -> ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer')) ; http://logs.ebdplus.com verify=False -> ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer')) ; http://logs.ebdplus.com verify=False -> ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer'))`

## 建议动作

1. 检查 OpenSearch 入口连通性（网络 ACL/防火墙/TLS 终端状态）。
2. 检查 MCP `opensearch` 服务端健康状态和凭证有效性。
3. 连通性恢复后立即补跑最近 48 小时聚合，确认是否存在真实 5xx 峰值。

_Automated report by Cursor Log Monitor_
