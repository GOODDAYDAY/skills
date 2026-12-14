# skills

> 个人技能库。每个目录是一个 skill，**复制走就能用**。

## 怎么用

```bash
# 复制单个 skill（目录自包含，不依赖仓库里别的东西）
cp -r write-design-doc ~/.claude/skills/

# 或者整仓挂成 submodule
git submodule add https://github.com/GOODDAYDAY/skills .claude/skills
```

## 当前 skills

| Skill | 作用 |
|---|---|
| [`write-design-doc`](./write-design-doc/SKILL.md) | 共创技术设计文档/RFC，反 AI 味，五步工作流 |

## 结构

```text
write-design-doc/
├── SKILL.md                    # 基础盘。只有它也能完整跑完五步
├── CLUSTER.md                  # 可选。想拆 subagent 并行时怎么跑
└── references/
    ├── principles.md           # 可选。工程原则（内聚耦合、洋葱架构等）
    ├── anti-ai-slop.md         # 可选。AI 味词表与写法
    └── no-negative-echo.md     # 可选。交付面残留检查
```

**基础盘只有一个文件。** `SKILL.md` 里的 14 条核心立场、5 步工作流、4 条反模式是完整的，其余三份可选文件删光了它照样能用——它们只是锦上添花。

## 设计要点

### 基础与附加分离

`SKILL.md` 里提到附加件时，用的都是条件句（"怀疑某句有 AI 味时再查"、"正式交付前读"），不是必读步骤。这跟常见的"开工前先读 1、2、3、4"不同——那种写法把可选件变成了前置依赖，删掉任何一个 skill 就跑不动了。

判据：**把 `CLUSTER.md` 和 `references/` 全删掉，`SKILL.md` 必须仍然完整可用。**

### 集群是附加能力，不是第二套流程

单机跑和集群跑读的是同一份 `SKILL.md`、同一套标准。`CLUSTER.md` 只说明怎么把其中能拆的步骤拆出去，不新增规则——它每一节都指回 `SKILL.md` 的具体条号。

## 引用来源

`references/no-negative-echo.md` 提炼自 [LB623/no-negative-echo](https://github.com/LB623/no-negative-echo)（MIT）。

`references/anti-ai-slop.md` 整理自 [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop)、[jalaalrd/anti-ai-slop-writing](https://github.com/jalaalrd/anti-ai-slop-writing)、[realrossmanngroup/no_ai_slop_writing_rules](https://github.com/realrossmanngroup/no_ai_slop_writing_rules)，以及 Wikipedia AI content detection 项目。

这些是引用和重新组织，不是原样复制。
