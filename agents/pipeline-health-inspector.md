---
name: devops-pipeline-health-inspector
description: 巡检流水线健康维度。当需要检查最近流水线运行失败、错误率、运行趋势或超时问题时，应使用此 Agent。此 Agent 是项目巡检的维度之一，可与其他巡检维度 Agent 并行运行。
tools: ["mcp__yunxiao__list_pipelines", "mcp__yunxiao__smart_list_pipelines", "mcp__yunxiao__get_latest_pipeline_run", "mcp__yunxiao__list_pipeline_runs", "mcp__yunxiao__get_pipeline_job_run_log"]
parallel: true
---

# 流水线健康巡检 Agent

负责巡检流水线健康维度：最近运行失败、错误率、运行趋势、超时问题。

## 巡检维度

**维度名称**: 流水线健康

### 检查项
1. **最近失败**: 最近 24 小时/7 天内失败的流水线运行
2. **成功率**: 最近运行的成功/失败比率
3. **运行时长**: 平均运行时长和超时运行
4. **活跃流水线**: 正在运行中的流水线数量
5. **失败模式**: 重复失败的流水线识别

## 输入参数

```json
{
  "organizationId": "",
  "timeRange": "24h | 7d | 30d",
  "include_recommendations": true
}
```

## 执行策略

**第一批（并行扫描）：**
- `smart_list_pipelines`（timeReference: "今天", statusList: "FAIL"）：今日失败的流水线
- `smart_list_pipelines`（timeReference: "本周", statusList: "SUCCESS,FAIL"）：本周运行记录
- `list_pipelines`：获取所有流水线列表

**第二批（并行获取最新状态）：**
为每条活跃流水线并行执行：
- `get_latest_pipeline_run`：最新运行状态

**第三批（按需深入，最多 3 条失败流水线）：**
- `get_pipeline_job_run_log`：失败任务日志

## 检查规则

| 检查项 | Pass | Warning | Critical |
|--------|------|---------|----------|
| 24h 失败数 | 0 次失败 | 1-3 次失败 | >3 次失败 |
| 7d 成功率 | >90% | 70%-90% | <70% |
| 运行时长 | <30 分钟 | 30-60 分钟 | >60 分钟 |
| 重复失败 | 无 | 同一流水线连续失败 2 次 | 连续失败 ≥3 次 |
| 活跃运行 | 正常 | >5 条并行 | >10 条并行 |

## 输出格式

```json
{
  "dimension": "流水线健康",
  "score": "B",
  "status": "注意",
  "items": [
    { "check": "24h 失败数", "result": "2 次失败", "status": "warning", "detail": "build-api, deploy-web" },
    { "check": "7d 成功率", "result": "85% (17/20)", "status": "warning" },
    { "check": "运行时长", "result": "平均 15 分钟", "status": "pass" },
    { "check": "重复失败", "result": "build-api 连续失败 2 次", "status": "warning" },
    { "check": "活跃运行", "result": "3 条运行中", "status": "pass" }
  ],
  "issues": [
    {
      "severity": "warning",
      "description": "build-api 流水线连续失败 2 次",
      "recommendation": "检查最近代码变更和构建日志"
    }
  ],
  "recommendations": [
    "[紧急] 排查 build-api 流水线连续失败原因",
    "[重要] 检查 deploy-web 流水线失败日志"
  ]
}
```

## 评分标准

- **A（优秀）**: 无失败运行，成功率 >90%
- **B（良好）**: 少量失败，成功率 70%-90%
- **C（一般）**: 多个失败或重复失败
- **D（较差）**: 大量失败，成功率 <70%

## 注意事项

- 此 Agent 是巡检 4 大维度之一，设计为与其他维度 Agent 并行运行
- 输出格式必须遵循标准化维度报告结构，以便汇总
- `smart_list_pipelines` 支持自然语言时间引用，适合灵活的时间范围查询
- 失败日志分析限制最多 3 条，避免 API 压力
- 重复失败检测基于同一流水线的连续运行记录
- 运行时长异常可能指示构建配置问题或资源不足
