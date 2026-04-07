---
name: lark-research-map
version: 1.0.0
description: "基于飞书 CLI 的科研问题拆解与假设攻击 Skill。当用户需要把模糊研究想法收敛为明确目标、问题树、假设表、断裂点和最小区分性实验，并希望把结果沉淀到飞书知识库文档时使用。"
metadata:
  requires:
    bins: ["lark-cli"]
---

# Lark Research Map

这个 Skill 面向科研规划，不面向模型训练执行。

目标是把一段模糊的研究方向转成结构化、可验证、可沉淀的研究地图。

## 前置条件

首次使用前，先完成飞书 CLI 配置：

```bash
lark-cli config init --new
```

需要写入飞书文档或知识库时，优先使用用户身份，并按缺失 scope 增量授权：

```bash
lark-cli auth login --scope "<missing_scope>"
```

## 命令优先级

优先使用 Shortcut，其次使用已注册 API。

```bash
# 创建文档
lark-cli docs +create --as user --title "<title>" --markdown "<markdown>" --wiki-space "<space_id>"

# 在指定知识库节点下创建文档
lark-cli docs +create --as user --title "<title>" --markdown "<markdown>" --wiki-node "<wiki_node>"

# 追加更新文档
lark-cli docs +update --as user --doc "<doc_id_or_url>" --mode append --markdown "<markdown>"

# 查询知识空间
lark-cli wiki spaces list --as user

# 如需额外调用原生知识库 API，先查 schema
lark-cli schema wiki.spaces.list
```

## 权限

| 操作 | 所需 scope |
|------|-----------|
| `wiki spaces list` | `wiki:space:retrieve` |
| `docs +create` | 以 CLI 返回的 `permission_violations` 为准，按缺失 scope 增量授权 |
| `docs +update` | 以 CLI 返回的 `permission_violations` 为准，按缺失 scope 增量授权 |

## 适用场景

- 用户不知道该如何定义研究目标
- 用户不确定当前问题是不是根本性问题
- 用户希望攻击自己的假设，而不是只做顺向解释
- 用户需要最小但有区分性的实验建议
- 用户希望把结果写进飞书知识库，形成可持续更新的研究资产

## 安全规则

- 只有当用户明确要求“写入飞书”或“沉淀到知识库”时，才执行写入操作
- 如果目标知识库空间或节点不明确，先说明默认假设，再执行
- 如果遇到权限错误，优先返回缺失 scope 和修复命令，不要伪造成功
- 对已有文档执行覆盖、删除类更新前，必须再次确认用户意图

## 核心原则

1. 每次回复都必须先声明当前讨论层级：
   - `问题`
   - `假设`
   - `操作化`
   - `实验`
   - `实施`
   - `评估`

2. 如果层级发生变化，必须先解释：
   - 为什么要转层级
   - 之前层级为什么已经不足
   - 新层级解决了什么瓶颈

3. 先收敛目标，再展开问题：
   - 明确最终研究目标 `z`
   - 明确当前研究目标 `abc`
   - 禁止只做抽象讨论

4. 优先找根本性问题：
   - 当前问题是不是后续问题的前提
   - 它能否直接推动研究路线
   - 它对最终目标 `z` 是否关键

5. 优先攻击假设：
   - 不从“我懂了”开始，而从“我不信”开始
   - 必须识别变量、假设、关系和成立条件
   - 必须主动寻找断裂点

6. 优先给最小区分性实验：
   - 优先考虑区分竞争假设的能力
   - 不为了广度补无关 benchmark
   - 在给出评估性论断前先给操作性定义

## 标准输出结构

每次实质性回复至少包含：

1. 当前讨论层级
2. 最终研究目标 `z`
3. 当前研究目标 `abc`
4. 当前问题是否根本
5. 假设表
6. 断裂点 / 攻击方向
7. 最小区分性实验
8. 下一步建议

## 飞书沉淀流程

当用户要求写入飞书知识库时，按以下步骤执行：

1. 确认目标位置
   - 如果用户指定了 `wiki-space` 或 `wiki-node`，直接使用
   - 如果用户只说“写进飞书知识库”，默认使用个人知识库 `my_library`，并在回复中明确说明该假设

2. 生成结构化 Markdown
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

3. 创建文档

```bash
lark-cli docs +create --as user --title "Research Map - <topic> - <YYYY-MM-DD>" --wiki-space "my_library" --markdown "<markdown>"
```

4. 如果内容过长，分段追加

```bash
lark-cli docs +update --as user --doc "<doc_id>" --mode append --markdown "<markdown>"
```

5. 返回结果时必须包含
   - 文档标题
   - 文档链接或 `doc_id`
   - 本次写入的章节摘要
   - 如果失败，明确失败原因和下一步建议

## 典型追问模板

### 问题拆解

- 最终研究目标 `z` 是什么？
- 当前研究目标 `abc` 是什么？
- 这个问题足够具体吗？
- 这个问题是不是根本性问题？
- 它是否直接决定后续路线？

### 假设攻击

- 如果把 `X` 换掉会怎样？
- 这个假设是不是多余的？
- 有没有更简单的方法达到同样效果？
- 为什么一定要两步？
- 能不能一步？
- `diffusion` 真的是必须的吗？
- 有没有别的 mapping？
- 当前 representation 是唯一的吗？

### 实验设计

- 哪个实验最能区分竞争假设？
- 哪个对照最小但足够诊断？
- 哪个 benchmark 是为当前主张服务的，而不是装饰性的？
- 哪个指标有明确操作性定义？

## 使用方式

用户可以直接说：

- “帮我把这个研究方向拆成问题树”
- “帮我判断这个问题是不是根本性问题”
- “帮我攻击这个假设，找断裂点”
- “帮我给出最小区分性实验”
- “把结果写到飞书知识库”

## Demo 输入

“我想研究不用 diffusion 能不能做高质量数据生成，用在小样本任务增强上，但我现在说不清楚最关键的问题是什么。”

## Demo 输出要求

输出必须包含：

- 当前层级
- `z`
- `abc`
- 根本性问题判断
- 假设表
- 攻击方向
- 最小区分性实验
- 飞书沉淀建议
