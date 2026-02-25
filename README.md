# Alibaba Cloud DevOps Assistant for Claude Code

Claude Code 插件，用于阿里云云效（Yunxiao）DevOps 平台管理。采用 **Sub-Agent + Skill** 架构，Skill 负责意图识别，Agent 负责干活，各自独立上下文、支持并行。**项目管理是核心能力**。

## 架构特点

```
┌─────────────────────────────────────────────────────────────┐
│  Skill Layer (触发器)                                         │
│  - 识别用户意图                                               │
│  - 决定调用哪个 Sub-Agent                                    │
│  - 汇总结果                                                   │
└─────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│  Sub-Agent 1 │   │  Sub-Agent 2 │   │  Sub-Agent N │
│  (独立上下文) │   │  (独立上下文) │   │  (独立上下文) │
└──────────────┘   └──────────────┘   └──────────────┘
```

### 为什么这样设计？

- 每个 Sub-Agent 有独立上下文，不会互相干扰
- 多个 Agent 可以并行跑，比如同时分析多个项目或多个迭代
- Skill 只管「什么时候触发」，Agent 只管「怎么干活」，各司其职

## 安装

### 1. 添加插件市场

```bash
/plugin marketplace add futuretea/alibabacloud-devops-assistant
```

### 2. 安装插件

```bash
/plugin install alibabacloud-devops-assistant@alibabacloud-devops-assistant
```

### 3. 验证安装

```bash
/plugin list
```

## 包含的技能

### 1. 项目管理（核心）

**触发词**: "工作项"、"创建需求"、"迭代进度"、"登记工时"、"工时报告"

**Sub-Agent**: `devops-workitem-tracker`、`devops-sprint-manager`、`devops-effort-analyst`

- 工作项全生命周期管理（需求/缺陷/任务/风险/史诗）
- 迭代管理与进度分析
- 工时跟踪（实际 vs 预估）
- 多项目并行统计
- 多迭代对比

### 2. 代码管理

**触发词**: "仓库列表"、"创建分支"、"合并请求"、"代码审查"

**Sub-Agent**: `devops-repo-navigator`、`devops-code-reviewer`

### 3. 流水线管理

**触发词**: "运行流水线"、"构建状态"、"查看日志"

**Sub-Agent**: `devops-pipeline-operator`

### 4. 应用交付

**触发词**: "部署"、"发布"、"部署单"、"变更请求"

**Sub-Agent**: `devops-deployment-manager`

### 5. 组织管理

**触发词**: "组织信息"、"成员列表"、"部门"、"角色"

**Sub-Agent**: `devops-org-explorer`

### 6. 项目巡检

**触发词**: "项目巡检"、"健康检查"、"项目体检"

**Sub-Agent**: `devops-project-inspector`（协调器）+ 4 个维度 Agent

- 4 大维度：工作项健康、迭代健康、流水线健康、代码健康
- 支持完整巡检（full）、快速巡检（quick）、专项巡检
- 多项目并行巡检
- 评分体系：A（优秀）→ B（良好）→ C（一般）→ D（较差）

## 项目结构

```
alibabacloud-devops-assistant/
├── agents/                    # 13 个 Sub-Agent 定义
│   ├── workitem-tracker.md    # 工作项跟踪器（核心）
│   ├── sprint-manager.md      # 迭代管理器（核心）
│   ├── effort-analyst.md      # 工时分析器（核心）
│   ├── org-explorer.md        # 组织探索器
│   ├── repo-navigator.md      # 仓库导航器
│   ├── code-reviewer.md       # 代码审查器
│   ├── pipeline-operator.md   # 流水线操作器
│   ├── deployment-manager.md  # 部署管理器
│   ├── project-inspector.md   # 项目巡检协调器
│   ├── workitem-health-inspector.md   # 巡检维度: 工作项健康
│   ├── sprint-health-inspector.md     # 巡检维度: 迭代健康
│   ├── pipeline-health-inspector.md   # 巡检维度: 流水线健康
│   └── code-health-inspector.md       # 巡检维度: 代码健康
├── skills/                    # 6 个 Skill 触发器
│   ├── project-management/    # 项目管理（最丰富）
│   ├── code-management/       # 代码管理
│   ├── pipeline-management/   # 流水线管理
│   ├── application-delivery/  # 应用交付
│   ├── organization-management/ # 组织管理
│   └── project-inspection/    # 项目巡检
├── .claude/                   # 工具权限配置
├── .claude-plugin/            # 插件元数据
├── CLAUDE.md
├── README.md
├── LICENSE
└── .gitignore
```

## 前置条件

- 安装 [Claude Code](https://claude.ai/code)
- 配置 [alibabacloud-devops-mcp-server](https://github.com/aliyun/alibabacloud-devops-mcp-server) 作为 MCP 服务器，名称为 `yunxiao`

## 许可证

MIT
