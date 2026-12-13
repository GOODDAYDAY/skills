# skills

> 个人技能库。**每个目录是一个独立 skill，复制走就能用**——不依赖仓库里别处的文件。

## 怎么用

把想要的 skill 目录整个复制到你的技能目录：

```bash
# 复制单个 skill（目录里自包含所有依赖）
cp -r write-design-doc ~/.claude/skills/

# 或整仓挂成 submodule
git submodule add https://github.com/GOODDAYDAY/skills .claude/skills
```

**目录自包含**是硬约定：`write-design-doc/` 里的 `PRINCIPLES.md`、`references/`、`sections/` 全都在目录内部，复制出去照样能跑。仓库根目录只有 README 和 git 配置，不放大任何 skill 需要的东西。

## 结构

```text
skills/
└── write-design-doc/           ← 一个 skill = 一个目录，自包含
    ├── SKILL.md                # 入口：编排器，单机/集群双模式
    ├── PRINCIPLES.md           # 工程基础要求（关注点分离/洋葱架构/架构自检）
    ├── sections/               # 01–07，每个大标题一个文件，可无限增补
    │   ├── 01-核心立场.md
    │   ├── 02-对齐问题.md
    │   ├── 03-一次性成文.md
    │   ├── 04-盲测.md
    │   ├── 05-全生命周期图.md
    │   ├── 06-QA章节.md
    │   └── 07-反模式.md
    ├── validators/
    │   └── checks.md           # 校验清单 + subagent 回报格式
    └── references/             # 外部资料引用
        ├── 反AI味词表.md        # 词/句式黑名单 + 结构性套路
        └── 反AI味写法.md        # 怎么写出人味的写法指南
```

## 当前 skills

| Skill | 作用 | 模式 |
|---|---|---|
| [`write-design-doc`](./write-design-doc/SKILL.md) | 共创技术设计文档/RFC，反 AI 味，五步工作流 | 单机 / 集群两种跑法 |

## 设计要点

### 一个 skill，两种模式

`write-design-doc` 没有拆成"单机版"和"集群版"。拆了就要维护两份，改一处忘一处。

现在是一个 `SKILL.md` 当编排器，判断走单机还是集群，两种模式**读同一批 `sections/`、过同一套校验**。模式只改变**谁来执行**，不改变**做什么、按什么标准**。

### 章节可无限增补

每个大标题一个文件，放在 `sections/` 下。加新内容 = 扔一个新的 `NN-主题.md` 进去，编排器按编号顺序读，不用改 `SKILL.md`。这也让集群模式下"一个章节派一个 subagent"成为自然操作。

### 校验与执行分离

`write-design-doc/validators/checks.md` 是独立文件，不是散落在正文里的 checkbox。每个 subagent 处理完自己的章节，回来过这套清单并交固定格式的回报（`status` / `gates` / `issues` / `artifact`）。

动态并行，但收口标准统一。

### 基础要求随 skill 走

`write-design-doc/PRINCIPLES.md` 是工程原则（关注点分离、洋葱架构、Worktree 禁令、八荣八耻、实现类回复的架构自检与文件清单格式）。

它**在 skill 目录内部**，不在仓库根部——这样你只复制 `write-design-doc/` 一个目录，基础要求就跟着走了。

## 引用来源

`references/` 下的资料整理自这些公开项目：

- [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop) — 14k stars，编辑草稿去除 AI 味
- [jalaalrd/anti-ai-slop-writing](https://github.com/jalaalrd/anti-ai-slop-writing) — 禁用词表 + 结构规则
- [realrossmanngroup/no_ai_slop_writing_rules](https://github.com/realrossmanngroup/no_ai_slop_writing_rules) — AI 写作特征检测
- Wikipedia AI content detection 项目、Carnegie Mellon 2025 语料研究

这些是**引用**，不是复制。原项目各自有许可证，这里是按设计文档场景重新组织的摘要与判据。
