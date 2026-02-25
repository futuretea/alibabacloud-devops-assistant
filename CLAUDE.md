# CLAUDE.md

本文件为 Claude Code (claude.ai/code) 提供处理此代码库的指导。

## 项目概述

这是一个 Claude Code 插件，提供阿里云云效（Yunxiao）DevOps 平台管理技能，**以项目管理为核心**，涵盖工作项跟踪、迭代管理、工时统计、代码管理、流水线操作、应用交付和组织导航。插件采用 **Sub-Agent + Skill** 架构，Skill 负责触发，Agent 负责干活。

## 项目结构

```
alibabacloud-devops-assistant/
├── .claude/
│   └── settings.local.json              # 工具权限配置
├── .claude-plugin/
│   ├── marketplace.json                 # 插件市场元数据
│   └── plugin.json                      # 插件元数据
├── agents/                              # Sub-Agent 定义
│   ├── workitem-tracker.md              # 工作项跟踪器 Agent（核心）
│   ├── sprint-manager.md               # 迭代管理器 Agent（核心）
│   ├── effort-analyst.md               # 工时分析器 Agent（核心）
│   ├── org-explorer.md                 # 组织探索器 Agent
│   ├── repo-navigator.md              # 仓库导航器 Agent
│   ├── code-reviewer.md               # 代码审查器 Agent
│   ├── pipeline-operator.md           # 流水线操作器 Agent
│   ├── deployment-manager.md          # 部署管理器 Agent
│   ├── project-inspector.md           # 项目巡检协调器 Agent
│   ├── workitem-health-inspector.md   # 巡检维度: 工作项健康
│   ├── sprint-health-inspector.md     # 巡检维度: 迭代健康
│   ├── pipeline-health-inspector.md   # 巡检维度: 流水线健康
│   └── code-health-inspector.md       # 巡检维度: 代码健康
├── skills/                             # Skill 触发器
│   ├── project-management/SKILL.md    # 项目管理（最丰富，3 个 Agent）
│   ├── code-management/SKILL.md       # 代码管理
│   ├── pipeline-management/SKILL.md   # 流水线管理
│   ├── application-delivery/SKILL.md  # 应用交付
│   ├── organization-management/SKILL.md # 组织管理
│   └── project-inspection/SKILL.md    # 项目巡检（多 Agent 并行）
├── .gitignore
├── CLAUDE.md                           # 本文件
├── LICENSE                             # MIT 许可证
└── README.md
```

## 架构：Sub-Agent + Skill

### Skill 层
- **目的**：意图识别和触发逻辑
- **职责**：决定调用哪个 Sub-Agent
- **特点**：轻量、快速、最小逻辑

### Sub-Agent 层
- **目的**：在隔离上下文中执行复杂操作
- **职责**：获取数据、执行分析、返回结构化结果
- **特点**：独立上下文、可并行、范围聚焦

### 为什么这样设计？

每个 Sub-Agent 有独立上下文，不会互相干扰；多个 Agent 可以并行跑，比如同时分析多个项目或多个迭代。Skill 只管「什么时候行动」，Agent 只管「怎么干」，职责清晰。

## Agent 定义

每个 Agent 定义包括：

```yaml
---
name: devops-agent-name
description: 何时使用此 Agent
tools: ["mcp__yunxiao__xxx"]  # 可用 MCP 工具
parallel: true                # 可与其他 Agent 并行运行
---

# Agent 职责
# 输入/输出格式
# 执行策略
```

## Skill 定义

Skill 委托给 Agent：

```yaml
---
name: skill-name
description: 触发条件...
version: 1.0.0
---

## 可用 Sub-Agent
- `agent-name` - 何时使用

## 并行模式
并行 Agent 执行示例

## 工作流
1. 解析用户请求
2. 确定 Agent 策略（单个/并行）
3. 启动 Sub-Agent
4. 汇总结果
```

## 并行执行模式

### 多项目工作项统计
```javascript
// 为每个项目并行启动 Agent
const projects = ["project-a", "project-b", "project-c"];
const tasks = projects.map(p => Task({
  subagent_type: "general-purpose",
  description: `统计项目 ${p} 工作项`,
  prompt: `你是 devops-workitem-tracker。统计项目 ${p} 的工作项状态分布。`
}));
const results = await Promise.all(tasks);
```

### 多迭代对比
```javascript
// 并行分析多个迭代
const sprints = ["sprint-3", "sprint-4"];
const tasks = sprints.map(s => Task({
  subagent_type: "general-purpose",
  description: `分析迭代 ${s}`,
  prompt: `你是 devops-sprint-manager。分析迭代 ${s} 的进度和完成率。`
}));
```

### 项目全景
```javascript
// 并行获取项目全景
const tasks = [
  Task({ ... prompt: `你是 devops-workitem-tracker。统计项目工作项状态分布。` }),
  Task({ ... prompt: `你是 devops-sprint-manager。分析当前迭代进度。` }),
  Task({ ... prompt: `你是 devops-effort-analyst。统计本周工时。` })
];
const results = await Promise.all(tasks);
```

## 可用 MCP 工具

**项目管理（核心）：**
- `mcp__yunxiao__search_projects` -- 搜索项目列表
- `mcp__yunxiao__get_project` -- 获取项目详情
- `mcp__yunxiao__search_workitems` -- 搜索工作项（支持丰富过滤）
- `mcp__yunxiao__get_work_item` -- 获取工作项详情
- `mcp__yunxiao__create_work_item` -- 创建工作项
- `mcp__yunxiao__update_work_item` -- 更新工作项
- `mcp__yunxiao__get_work_item_types` -- 获取工作项类型
- `mcp__yunxiao__list_work_item_types` -- 列出工作项类型
- `mcp__yunxiao__get_work_item_type` -- 获取工作项类型详情
- `mcp__yunxiao__get_work_item_type_field_config` -- 获取类型字段配置
- `mcp__yunxiao__get_work_item_workflow` -- 获取工作流配置
- `mcp__yunxiao__list_work_item_comments` -- 列出工作项评论
- `mcp__yunxiao__create_work_item_comment` -- 创建工作项评论
- `mcp__yunxiao__list_work_item_relation_work_item_types` -- 列出关联工作项类型

**迭代管理：**
- `mcp__yunxiao__list_sprints` -- 列出迭代
- `mcp__yunxiao__get_sprint` -- 获取迭代详情
- `mcp__yunxiao__create_sprint` -- 创建迭代
- `mcp__yunxiao__update_sprint` -- 更新迭代

**工时管理：**
- `mcp__yunxiao__list_current_user_effort_records` -- 当前用户工时记录
- `mcp__yunxiao__list_effort_records` -- 列出工时记录
- `mcp__yunxiao__create_effort_record` -- 创建工时记录
- `mcp__yunxiao__update_effort_record` -- 更新工时记录
- `mcp__yunxiao__list_estimated_efforts` -- 列出预估工时
- `mcp__yunxiao__create_estimated_effort` -- 创建预估工时
- `mcp__yunxiao__update_estimated_effort` -- 更新预估工时

**组织管理：**
- `mcp__yunxiao__get_current_organization_info` -- 获取当前组织信息
- `mcp__yunxiao__get_user_organizations` -- 获取用户组织列表
- `mcp__yunxiao__get_current_user` -- 获取当前用户信息
- `mcp__yunxiao__list_organization_departments` -- 列出部门
- `mcp__yunxiao__search_organization_members` -- 搜索成员
- `mcp__yunxiao__list_organization_roles` -- 列出角色

**代码管理：**
- `mcp__yunxiao__list_repositories` -- 列出仓库
- `mcp__yunxiao__get_repository` -- 获取仓库详情
- `mcp__yunxiao__list_branches` -- 列出分支
- `mcp__yunxiao__create_branch` -- 创建分支
- `mcp__yunxiao__list_files` -- 列出文件
- `mcp__yunxiao__get_file_blobs` -- 获取文件内容
- `mcp__yunxiao__list_change_requests` -- 列出合并请求
- `mcp__yunxiao__create_change_request` -- 创建合并请求
- `mcp__yunxiao__compare` -- 代码对比

**流水线管理：**
- `mcp__yunxiao__list_pipelines` -- 列出流水线
- `mcp__yunxiao__get_pipeline` -- 获取流水线详情
- `mcp__yunxiao__create_pipeline_run` -- 运行流水线
- `mcp__yunxiao__get_pipeline_run` -- 获取运行详情
- `mcp__yunxiao__get_latest_pipeline_run` -- 获取最新运行
- `mcp__yunxiao__smart_list_pipelines` -- 智能搜索流水线
- `mcp__yunxiao__create_pipeline_from_description` -- 从描述创建流水线
- `mcp__yunxiao__get_pipeline_job_run_log` -- 获取任务日志

**应用交付：**
- `mcp__yunxiao__list_applications` -- 列出应用
- `mcp__yunxiao__get_application` -- 获取应用详情
- `mcp__yunxiao__create_change_order` -- 创建部署单
- `mcp__yunxiao__list_app_release_workflows` -- 列出发布流程
- `mcp__yunxiao__execute_app_release_stage` -- 执行发布阶段

## 何时使用 Sub-Agent

### 始终使用 Sub-Agent 的场景
- 需要多步分析或多源数据获取（工作项详情 + 评论 + 工作流）
- 可并行化的调用（多项目、多迭代、多流水线）
- 复杂的进度分析或工时偏差分析
- 项目巡检（系统化多维度健康检查）

### 直接调用 MCP 工具的场景
- 已知具体参数的简单查询（获取单个工作项、查看项目列表）
- 参数明确的单工具调用（搜索项目、列出迭代）
- 简单的 CRUD 操作（创建工作项、登记工时）

## 项目巡检（多 Agent 并行）

巡检采用多 Agent 并行架构，4 个维度各有专属 Agent 同时执行：

| 维度 | Agent | 职责 |
|------|-------|------|
| 1. 工作项健康 | `workitem-health-inspector` | 逾期、阻塞、未分配工作项 |
| 2. 迭代健康 | `sprint-health-inspector` | 进度、速率、剩余工作量 |
| 3. 流水线健康 | `pipeline-health-inspector` | 最近失败、成功率、错误率 |
| 4. 代码健康 | `code-health-inspector` | 待审查 MR、过期分支 |

巡检范围 → Agent 调度：
- **full**：4 个 Agent 并行（完整巡检）
- **quick**：2 个 Agent 并行（工作项 + 迭代）
- **workitems/sprints/pipelines/code**：1 个 Agent

多项目巡检时，每个项目同时启动一组维度 Agent（N 项目 × 4 Agent 全并行）。

评分体系：A（优秀）→ B（良好）→ C（一般）→ D（较差）

## 添加新组件

### 添加 Sub-Agent

1. 创建 `agents/<agent-name>.md`
2. 定义 Agent 名称、描述、工具、并行能力
3. 记录输入/输出格式
4. 从相关 Skill 引用

### 添加 Skill

1. 创建 `skills/<skill-name>/SKILL.md`
2. 在前言中定义触发条件
3. 记录调用哪个 Sub-Agent
4. 提供并行执行模式

## 重要说明

- Sub-Agent 使用 `subagent_type: "general-purpose"` 运行
- 向 Sub-Agent 提供清晰的结构化提示，在 Skill 层处理 Agent 失败
- Agent 名称统一使用 `devops-` 前缀
- 所有 MCP 工具使用 `mcp__yunxiao__` 前缀
- 大多数操作需要 `organizationId`，优先从 `get_current_organization_info` 获取
- 项目管理是核心能力，有 3 个专属 Agent（workitem-tracker、sprint-manager、effort-analyst）
