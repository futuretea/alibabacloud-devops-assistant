---
name: devops-organization-management
description: This skill should be used when the user asks to "show organization", "list members", "find user", "departments", "roles", "who am I", "组织信息", "成员列表", "搜索成员", "部门", "角色", "当前用户", "我的信息", or discusses organization structure navigation (组织结构导航).
version: 1.0.0
---

# 云效组织管理

探索和导航云效组织结构：组织信息、部门、成员、角色。

## 主要 Sub-Agent

### `devops-org-explorer`
**用于**: 组织结构探索
**能力**:
- 查看当前组织和用户信息
- 浏览部门结构
- 搜索和查看成员信息
- 查看角色列表

**传递参数**:
```json
{
  "action": "current_org | list_orgs | departments | members | search_member | roles",
  "organizationId": "",
  "keyword": "",
  "departmentId": ""
}
```

## 决策树

```
用户请求：
├─ "我是谁" / "当前用户" / "我的信息"
│  └─ 使用: devops-org-explorer（action: "current_org" + get_current_user）
│
├─ "组织信息" / "当前组织"
│  └─ 使用: devops-org-explorer（action: "current_org"）
│
├─ "部门列表" / "组织架构"
│  └─ 使用: devops-org-explorer（action: "departments"）
│
├─ "成员列表" / "团队成员"
│  └─ 使用: devops-org-explorer（action: "members"）
│
├─ "搜索成员" / "找人" / "谁是 XXX"
│  └─ 使用: devops-org-explorer（action: "search_member"，keyword: "XXX"）
│
├─ "角色列表" / "权限角色"
│  └─ 使用: devops-org-explorer（action: "roles"）
│
└─ "组织概览" / "组织全景"
   └─ devops-org-explorer 内部并行获取组织信息 + 部门 + 成员 + 角色
```

## 并行执行模式

### 组织全面概览
```
用户: "组织概览"

→ devops-org-explorer 内部并行：
  - get_current_organization_info（组织信息）
  - list_organization_departments（部门列表）
  - list_organization_members（成员列表）
  - list_organization_roles（角色列表）
```

## 注意事项

- `get_current_organization_info` 和 `get_current_user` 基于 Token 返回，不需要额外参数
- 大多数其他操作需要 `organizationId`，优先从 `get_current_organization_info` 获取
- `search_organization_members` 支持按用户名、登录名、邮箱、手机号模糊搜索
- 组织信息是其他操作的基础，常作为第一步获取 `organizationId`
