# skills

> 个人技能库。**每个目录是一个独立 skill**，不是一个项目里塞一堆碎片。

## 结构约定

```text
skills/
├── CLAUDE.md              # 工程基础要求（硬复制自 my-harness-desktop 的 goody-hao 插件）
├── write-design-doc/      # skill 一
│   ├── SKILL.md           # 入口：编排器
│   ├── sections/          # 章节，可无限增补
│   └── validators/        # 校验清单
└── <下一个-skill>/        # skill 二，同样是目录
    ├── SKILL.md
    ├── sections/
    └── validators/
```

新增一个 skill = 新建一个目录 + 一个 `SKILL.md`。不要往别人的 skill 目录里塞东西。

## 当前 skills

| Skill | 作用 | 模式 |
|---|---|---|
| [`write-design-doc`](./write-design-doc/SKILL.md) | 共创技术设计文档/RFC，反 AI 味，五步工作流 | 单机 / 集群两种跑法 |

## 设计要点

### 一个 skill，两种模式

`write-design-doc` 没有拆成"单机版"和"集群版"两个 skill。拆了就要维护两份，改一处忘一处。

现在是一个 `SKILL.md` 当编排器，判断走单机还是集群，两种模式**读同一批 `sections/`、过同一套校验**。模式只改变**谁来执行**，不改变**做什么、按什么标准**。

### 章节可无限增补

每个大标题一个文件，放在 `sections/` 下。加新内容 = 扔一个新的 `NN-主题.md` 进去，编排器按编号顺序读，不用改 `SKILL.md`。这也让集群模式下"一个章节派一个 subagent"成为自然操作。

### 校验与执行分离

`validators/checks.md` 是独立文件，不是散落在正文里的 checkbox。每个 subagent 处理完自己的章节，回来过这套清单并交固定格式的回报（`status` / `gates` / `issues` / `artifact`）。

动态并行，但收口标准统一——这是"动态也要遵循规律"的落点。

## 怎么用

把本仓库放到技能发现目录，或直接用 submodule 挂进项目：

```bash
git submodule add <this-repo> .claude/skills
```

调用：

```text
/write-design-doc "给 XX 模块写个设计文档"
/write-design-doc "给 XX 模块写个设计文档" --cluster
```

## 基础要求

[`CLAUDE.md`](./CLAUDE.md) 是硬复制过来的工程原则：关注点分离、洋葱架构、Worktree 禁令、八荣八耻、实现类回复的架构自检与文件清单格式。

它是**源**，不在别处另存副本。`write-design-doc` 的 1.13 讲的是同一套东西在设计文档语境下的具体判据，不是第二份定义。
