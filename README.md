# AI Skills & Command 经验包

这个仓库用于沉淀与复用 AI 相关的实践经验，包括：
- Skills（可安装到 Codex 的技能包）
- Commands（高频可复用的命令与脚本）
- Playbooks（场景化流程）
- Prompts（稳定可复用的提示词模板）
- Notes（踩坑记录、最佳实践、复盘）

## 目标

1. 把一次性经验变成可复用资产。
2. 让常见任务有统一标准、统一入口、统一质量。
3. 支持个人与团队快速复制成功做法。

## 推荐目录结构

```text
ai-skills/
├─ skills/                 # 各类可安装 skill（每个目录一个 skill）
│  └─ <skill-name>/
│     ├─ SKILL.md
│     ├─ scripts/
│     ├─ references/
│     └─ assets/
├─ commands/               # 可直接执行的命令、脚本片段
├─ playbooks/              # 任务流程（如：需求分析、代码评审、发布回滚）
├─ prompts/                # 提示词模板与示例
├─ notes/                  # 经验总结、踩坑记录
└─ README.md
```

## 经验包编写规范

- 一条经验只解决一个明确问题。
- 给出适用场景、前置条件、输入输出、边界条件。
- 优先提供可执行脚本或命令，减少纯概念描述。
- 每条经验至少包含一个真实案例。
- 对高风险操作标注风险与回滚方案。

## Skill 目录最小要求

每个 skill 至少包含：
- `SKILL.md`（必须）
  - `name`: 技能名
  - `description`: 触发条件与用途（写具体）
- 可选：`scripts/`、`references/`、`assets/`

## 命名建议

- skill 名称：`kebab-case`，如 `api-test-writer`
- playbook 文件：`场景-动作.md`，如 `代码评审-后端服务.md`
- command 文件：`工具-目的.ps1` / `工具-目的.sh`

## 经验记录模板

```markdown
# 标题

## 场景

## 问题

## 解决方案

## 操作步骤

## 验证方式

## 风险与回滚

## 复盘
```

## 里程碑建议

- M1：完成目录搭建 + 3 个高频经验包
- M2：沉淀 5 个可安装 skills
- M3：建立“新增经验包 PR 检查清单”

## 维护原则

- 每月清理失效内容。
- 每次复盘至少补充 1 条可复用经验。
- 经验包默认面向“可执行”，而不是“可阅读”。

---

如果你要，我可以下一步直接帮你初始化 `skills/`、`commands/`、`playbooks/`、`prompts/`、`notes/` 五个目录，并附上每个目录的示例文件。
