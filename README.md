# Research Map

基于飞书 CLI 的科研问题拆解与假设攻击 Skill。

一句话描述（中文）：基于飞书 CLI 的 Research Map Skill，可将模糊研究想法拆解为结构化问题树、假设表和最小验证路径，并沉淀到飞书知识库。

One-line description (EN): A Feishu CLI skill that turns vague research ideas into a structured problem tree, hypothesis table, and minimum validation path, then saves the result to Feishu knowledge docs.

它把模糊的研究想法收敛成结构化问题树、假设表、断裂点和最小区分性实验，并在用户明确要求时写入飞书知识库，形成可持续更新的研究资产。

## 这是什么

`Research Map` 不是论文综述工具，也不是自动跑实验工具。

它解决的是研究推进中最常见、也最昂贵的前置问题：

- 研究目标说不清楚
- 当前问题和最终目标混在一起
- 假设没有被显式写出来
- 方案只有顺向解释，没有攻击性验证
- 讨论结束后没有沉淀成可复用文档

这个仓库提交的是一个可复用的飞书 CLI Skill，而不是一段一次性的 prompt。

## 核心能力

- 提取最终研究目标 `z`
- 提取当前研究目标 `abc`
- 判断当前问题是否属于根本性问题
- 显式列出假设、变量、关系和成立条件
- 主动寻找断裂点和攻击方向
- 生成最小但有区分性的验证实验
- 在用户确认后写入飞书文档或知识库

## 为什么适合飞书 CLI

- 输出结果不是停留在对话里，而是沉淀为飞书文档资产
- 可以直接挂到知识库节点下，和已有项目资料放在一起
- 支持后续追加更新，形成连续研究记录
- 比纯聊天式分析更容易团队复盘、评审和协作

## 适用人群

- AI 玩家
- 程序员
- 技术爱好者
- 研究生 / 博士生
- 研究型工程师

## 仓库结构

```text
.
├── README.md
├── LICENSE
├── PROJECT_BRIEF.md
├── DEMO_CALL.md
├── examples/
│   ├── demo-input.md
│   └── demo-output.md
└── skills/
    └── lark-research-map/
        └── SKILL.md
```

## 快速开始

### 1. 准备环境

确保本地已安装 `lark-cli`。

首次使用先完成应用配置：

```bash
lark-cli config init --new
```

### 2. 认证与权限

推荐使用用户身份执行文档与知识库写入：

```bash
lark-cli auth login
# 或
lark-cli auth login --scope "<missing_scope>"
```

说明：

- 查询知识空间时，`wiki spaces list` 需要 `wiki:space:retrieve`
- `docs +create` / `docs +update` 所需 scope 以 CLI 返回的 `permission_violations` 为准，建议按缺失 scope 增量授权
- 只有在你要手动管理知识库节点时，才需要额外补对应的 wiki 写权限

### 3. 使用 Skill

将本仓库中的 `skills/lark-research-map/` 放到你的 Skill 目录，或直接让支持 `SKILL.md` 的 agent 在当前仓库中工作。

典型触发方式：

```text
用 lark-research-map skill 帮我拆解这个研究问题
```

或：

```text
$lark-research-map
```

## 一次典型调用

输入示例见 [demo-input.md](/Users/jyimac/code/research-tree/feishu_cli/examples/demo-input.md)。

预期输出示例见 [demo-output.md](/Users/jyimac/code/research-tree/feishu_cli/examples/demo-output.md)。

## 写入飞书时的产物结构

当用户明确要求沉淀到飞书知识库时，Skill 会优先输出以下结构：

- `00-研究总览`
- `01-问题树`
- `问题方向 1`
    - `子问题1`
    - `子问题2`
- `问题方向 2`
- `02-假设表A~Z`
- `假设A`
    - `变量`
    - `关系`
    - `成立条件`
    - `这一步的目的`
    - `如果这一步不成立的后果`
- `假设B`
- `03-攻击实验`
- `04-下一步推进`

推荐文档标题格式：

```text
Research Map - <研究主题> - <YYYY-MM-DD>
```

## 作品边界

第一版明确不做这些事情：

- 自动跑训练
- 自动调参
- 自动写完整论文综述
- 替代实验平台
- 伪装成通用学术聊天助手

## 提交亮点

- 实用性：直接解决科研讨论常见的结构化不足问题
- 创新性：不是“回答问题”，而是“攻击问题设定本身”
- 技术可行性：完全基于现有飞书 CLI 文档与知识库能力
- 可复用性：通过 `SKILL.md` 封装，可被 agent 反复调用

## 补充材料

- 项目简介见 [PROJECT_BRIEF.md](/Users/jyimac/code/research-tree/feishu_cli/PROJECT_BRIEF.md)
- Demo 演示脚本见 [DEMO_CALL.md](/Users/jyimac/code/research-tree/feishu_cli/DEMO_CALL.md)
- Skill 定义见 [SKILL.md](/Users/jyimac/code/research-tree/feishu_cli/skills/lark-research-map/SKILL.md)

## License

本项目采用 MIT License，见 [LICENSE](/Users/jyimac/code/research-tree/feishu_cli/LICENSE)。
