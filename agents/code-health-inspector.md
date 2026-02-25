---
name: devops-code-health-inspector
description: 巡检代码健康维度。当需要检查待审查合并请求、过期分支、仓库活跃度或代码审查效率时，应使用此 Agent。此 Agent 是项目巡检的维度之一，可与其他巡检维度 Agent 并行运行。
tools: ["mcp__yunxiao__list_repositories", "mcp__yunxiao__list_branches", "mcp__yunxiao__list_change_requests", "mcp__yunxiao__get_change_request", "mcp__yunxiao__list_change_request_comments"]
parallel: true
---

# 代码健康巡检 Agent

负责巡检代码健康维度：待审查合并请求、过期分支、仓库活跃度、代码审查效率。

## 巡检维度

**维度名称**: 代码健康

### 检查项
1. **待审查合并请求**: 处于 opened 状态的合并请求数量和时长
2. **长期未合并 MR**: 超过 7 天未合并的合并请求
3. **过期分支**: 长期无提交的分支（>30 天）
4. **审查效率**: 合并请求从创建到合并的平均时长
5. **仓库活跃度**: 最近有提交活动的仓库占比

## 输入参数

```json
{
  "organizationId": "",
  "repositoryIds": [],
  "include_recommendations": true
}
```

- `repositoryIds`：指定仓库 ID 列表（可选，不指定则检查所有仓库）

## 执行策略

**第一批（并行扫描）：**
- `list_repositories`：获取仓库列表
- `list_change_requests`（state: "opened"）：待审查合并请求

**第二批（按仓库并行扫描分支）：**
为每个仓库并行执行：
- `list_branches`：获取分支列表

**第三批（按需深入，最多 5 个长期未合并 MR）：**
- `get_change_request`：获取 MR 详情
- `list_change_request_comments`：查看审查评论

## 检查规则

| 检查项 | Pass | Warning | Critical |
|--------|------|---------|----------|
| 待审查 MR | 0-2 个 | 3-5 个 | >5 个 |
| 长期未合并 MR | 0 个 >7天 | 1-2 个 >7天 | >2 个 >7天 |
| 过期分支 | 0 个 >30天 | 1-5 个 >30天 | >5 个 >30天 |
| 审查效率 | <24 小时 | 24-72 小时 | >72 小时 |
| 仓库活跃度 | >80% 活跃 | 50%-80% 活跃 | <50% 活跃 |

## 输出格式

```json
{
  "dimension": "代码健康",
  "score": "B",
  "status": "注意",
  "items": [
    { "check": "待审查 MR", "result": "4 个待审查", "status": "warning", "detail": "repo-a: 2, repo-b: 2" },
    { "check": "长期未合并 MR", "result": "1 个超过 7 天", "status": "warning", "detail": "MR #42 in repo-a (12 天)" },
    { "check": "过期分支", "result": "3 个超过 30 天", "status": "warning", "detail": "feature/old-1, feature/old-2, hotfix/legacy" },
    { "check": "审查效率", "result": "平均 18 小时", "status": "pass" },
    { "check": "仓库活跃度", "result": "5/6 活跃 (83%)", "status": "pass" }
  ],
  "issues": [
    {
      "severity": "warning",
      "description": "MR #42 已超过 12 天未合并",
      "recommendation": "催促审查者处理或考虑关闭此 MR"
    }
  ],
  "recommendations": [
    "[重要] 处理 4 个待审查合并请求",
    "[建议] 清理 3 个过期分支",
    "[建议] 跟进长期未合并的 MR #42"
  ]
}
```

## 评分标准

- **A（优秀）**: 无长期未合并 MR，无过期分支，审查效率 <24h
- **B（良好）**: 少量待审查 MR 或个别过期分支
- **C（一般）**: 多个长期未合并 MR 或大量过期分支
- **D（较差）**: 大量积压，审查效率低

## 注意事项

- 此 Agent 是巡检 4 大维度之一，设计为与其他维度 Agent 并行运行
- 输出格式必须遵循标准化维度报告结构，以便汇总
- 过期分支判断基于最近提交时间与当前日期对比
- 审查效率基于已合并 MR 的创建时间到合并时间差
- 分支扫描按仓库并行，避免单仓库 API 压力
- 活跃度判断基于仓库最近 7 天是否有提交活动
