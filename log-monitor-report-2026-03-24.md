# ⚠️ [P1 WARNING] 生产日志监控报告（数据源异常）

- Date: 2026-03-24
- Run timestamp (UTC): 2026-03-24T01:06:43Z

## 核心指标

- Total request count: N/A（无法从 OpenSearch 获取）
- 5xx error count: N/A（查询失败）
- 5xx percentage: N/A

## Top 5 error endpoints

当前无法计算（Query B 执行失败，未返回聚合结果）。

## Trend vs yesterday

- 与昨日（2026-03-23）相比：无法判定（昨日与今日均未获取到有效 5xx 计数）。
- 新出现错误端点：无法判定。
- 是否超过 200% 突增：无法判定。

## 错误详情（按异常处理要求记录）

1. MCP 调用异常：`opensearch` 服务器不可用（`Server "opensearch" not found`）。
2. 直接连接 OpenSearch 异常：到日志集群的 TLS 连接在握手阶段被重置（connection reset by peer）。
3. Query A / Query B / Query C 均未成功返回结果，因此无法进行状态分布、端点聚合与严重度精确计算。
4. `index not found` 回退逻辑未触发：未收到 OpenSearch 业务层错误响应（连接在请求受理前失败）。

## 建议动作

- 立即检查 Cursor 运行环境中的 MCP 配置，确认 `opensearch` server 已正确注册并可访问。
- 检查到日志集群的网络连通性（防火墙、WAF、证书链、TLS 协议兼容性）。
- 在恢复后补跑 Query A/B/C，并回填今日统计以恢复趋势连续性。

_Automated report by Cursor Log Monitor_
