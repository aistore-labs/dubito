# dubito

**面向 Claude Code 技能（Skill）的笛卡尔式骨架挖掘引擎**

> *Dubito ergo cogito ergo sum* — "我怀疑，故我思考，故我存在。" — 笛卡尔

---

## 为什么叫 dubito？

笛卡尔的整套认识论建立在系统性怀疑之上：在接受任何主张之前，先把它剥离到最可信的内核。dubito 将同样的逻辑应用到任务探索——在动手构建任何东西之前，先让 AI 系统性地怀疑表层措辞，挖掘出真正的骨架。

当用户说"我有个想法"或"帮我想想这个方向"时，表面的文字几乎从来都不是真正的任务。dubito 驱动一套结构化对话：AI 以多选题形式提出假设，用户验证，真实骨架逐步浮现。

---

## 它做什么

dubito 运行一套 4 阶段骨架挖掘（Skeleton Discovery）流程：

| 阶段 | 名称 | 目标 |
|---|---|---|
| 1 | 骨架挖掘（Skeleton Discovery） | AI 组装"问题即假设"；推测-验证-更新循环（Hypothesize-Verify-Update Loop）不断缩小范围 |
| 2 | 骨架浮现（Skeleton Emergence） | 推测稳定——AI 明确陈述骨架 |
| 3 | 击打碰撞（Collision Testing） | 浮动配方（Floating Recipe）对骨架做压力测试；完备性在压力下浮现 |
| 4 | 回流深化（Loop Back） | 碰撞产出深化骨架；重新进入阶段 1 |

**核心洞察**：完备性**不是**阶段 1 的目标。阶段 1 只搭架子，完备由阶段 3 碰撞产出。AI 的职责是提供专业的模板让用户直接回答——而不是启发用户思考。

---

## 安装

**通过 Claude Code 插件市场——用户级（推荐）：**

在任意 Claude Code 会话中执行：

```
/plugin marketplace add aquarius-wing/dubito
/plugin install dubito@dubito
```

安装到**用户级**作用域——本机所有项目都可用。

**通过 Claude Code 插件市场——项目级（与协作者共享）：**

如果你想让某个仓库的所有协作者都自动启用 dubito，安装到项目级即可。
安装状态会写入该仓库的 `.claude/settings.json`，任何人打开这个项目都会拿到同一份插件配置。

在终端中，于目标仓库目录下执行：

```bash
claude plugin marketplace add aquarius-wing/dubito
claude plugin install dubito@dubito --scope project
```

然后把 `.claude/settings.json` 提交到 git，团队其他人就能自动获取。

**手动安装（克隆仓库）：**

```bash
git clone https://github.com/aquarius-wing/dubito ~/dubito
```

然后在 Claude Code 中将其作为本地 marketplace 添加：

```
/plugin marketplace add ~/dubito
/plugin install dubito@dubito
```

**粘贴到大模型（免安装）：**

不使用 Claude Code 也可以——任意大模型（Claude.ai、ChatGPT、Gemini 等）都能用 dubito。
打开本仓库的 [`SKILL.md`](https://github.com/aquarius-wing/dubito/blob/main/skills/dubito/SKILL.md)，
复制全文粘贴到你的大模型对话作为系统 / 上下文消息，模型即可在后续对话中按 dubito 的 4 阶段流程工作。

---

## 使用方式

当你描述一个模糊或探索性任务时，dubito 会自动激活。触发示例：

```
"想做一个超前时代的产品"
"帮我想想这个创业方向"
"我有个想法，不知道从哪里切入"
"I have an idea for a tool, not sure where to start"
"thinking about building something for X, not sure if it makes sense"
```

dubito 会以第一组问题开场——3-5 个问题同时给出，每个问题包含 3-4 个 AI 的具体假设选项，加一个自由输入（"自己输入"）出口。几轮之后，骨架浮现。

**不触发**的情况：任务已经具体定义、在修复缺陷（Bug）、执行已知流程，或用户明确拒绝骨架挖掘。

---

## 工程实践

在 4 阶段流程之外，SKILL.md 定义了三项让 dubito 跨会话持续复利的工程实践：**阶段产物（Phase Artifacts）**（每个阶段退出时写入一份结构化 `.md` 文件，经用户确认后提交到仓库）、**锚定概念锁定（Anchor Concept Locking）**（在阶段 1 和阶段 2 中识别并锁定用户创造的承重术语，防止概念漂移）、**并行碰撞模式（Parallel Collision Patterns）**（三种种子配置——调解者、纠偏者、红队——用于在阶段 3 中以并行子智能体结构做压力测试）。

---

## 延伸阅读

- [`SKILL.md`](./skills/dubito/SKILL.md) — 给 AI 看的执行指南（4 阶段流程、工程实践、反面模式（Anti-Pattern）、完整示例）

---

## 许可证

MIT — 详见 [LICENSE](./LICENSE)
