# yilijing-question

易立竞式提问 Skill。它不是人物扮演，而是把易立竞长期深度访谈中可复用的提问方法提炼成一个可运行的 Codex / Claude Skill。

核心用途：

- 设计人物访谈、播客、短视频采访提纲
- 把套话问具体
- 生成低压、中压、高压的问题阶梯
- 为回答、路演、访谈做压力测试
- 设计追问脚本，识别逃避点、矛盾点和责任点

## 使用场景

可以这样触发：

- `用易立竞问`
- `易立竞式提问`
- `帮我设计采访提纲`
- `把这个回答继续追问`
- `把套话问具体`
- `帮我做一组有冲击力但不刻薄的问题`

## 安装

把本仓库放到本地 Skill 目录，例如：

```powershell
git clone https://github.com/iotwlw/yilijing-question.git "$env:USERPROFILE\.codex\skills\yilijing-question"
```

或复制到项目级 Skill 目录：

```powershell
git clone https://github.com/iotwlw/yilijing-question.git ".codex\skills\yilijing-question"
```

Skill 名称：

```yaml
name: yilijing-question
```

## 目录结构

```text
.
├── SKILL.md
└── references
    ├── research
    │   ├── 01-writings.md
    │   ├── 02-conversations.md
    │   ├── 03-expression-dna.md
    │   ├── 04-external-views.md
    │   ├── 05-decisions.md
    │   ├── 06-timeline.md
    │   └── 07-synthesis.md
    └── sources
        └── source-index.md
```

## 方法原则

易立竞式提问的冲击力不来自刻薄，而来自准确：

- 先做案头工作，再提尖锐问题
- 先问事实，再问评价
- 把抽象词追问到具体行为
- 把前后矛盾摆出来
- 对强者可以加压，对创伤和弱势对象要建立边界
- 每个硬问题都必须能回答“为什么必须问”

## 边界

本 Skill 基于公开资料提炼，非易立竞本人观点。调研材料主要来自公开报道、节目页、出版社图书页和媒体评论。没有完整节目逐字字幕，因此具体句式是方法归纳，不是原话复刻。

