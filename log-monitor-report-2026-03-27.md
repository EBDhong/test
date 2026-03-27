# 2026-03-27 生产日志监控报告

Run timestamp: 2026-03-27T01:03:57Z

⚠️ [P1 WARNING] 监控查询失败，当前轮次无法获取有效日志聚合结果

- Date: 2026-03-27
- Total request count: N/A（查询失败）
- 5xx error count and percentage: N/A（查询失败）
- Top 5 error endpoints: 无（查询失败，未返回聚合桶）
- Trend vs yesterday: 无法计算（上一轮 total_5xx = -1，本轮同样未获取成功）

## 查询执行与错误详情

1. MCP 调用失败：
   - `opensearch` 服务器在当前会话中不可用（Server "opensearch" not found）。
2. 直连 OpenSearch 回退失败：
   - 使用环境变量 `OPENSEARCH_HOSTS/OPENSEARCH_USERNAME/OPENSEARCH_PASSWORD` 访问时返回：
     - `ConnectionError: ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer'))`
3. 受影响查询：
   - Query A（5xx 总量、状态分布、4h 趋势）失败
   - Query B（Top 20 错误端点）失败
   - Query C（今日全量状态分布）失败
4. Index not found 回退策略说明：
   - 未收到 `index_not_found_exception`，因此未触发该分支；
   - 当前失败发生在网络连接层（TCP/TLS reset），无法进入索引存在性校验阶段。

## 建议动作

1. 检查 Cursor 环境中的 MCP 配置，确认 `opensearch` 服务器及 `search_documents` 工具已正确暴露。
2. 检查 Agent 到 OpenSearch 集群的网络连通性（ACL、防火墙、网关、TLS 终止策略）。
3. 网络恢复后重跑同一批查询，补齐今天/昨天对比并重新评估告警等级。

_Automated report by Cursor Log Monitor_
