# scientific-writing

用于起草、修改、润色和审读英文原创科研论文的 Codex skill。支持把中文研究材料组织成英文正文，核对摘要、图表与结论，并从当前稿件提炼投稿文字。默认论文正文使用英文，解释使用中文，遵循用户指定的语言和编辑范围。

四本教材整理为 **17个方法簇、157条可回查的方法记录**。另有两份按需读取的实践指南，提供从数据写到结论、忠实转写和投稿短文的自拟示例。使用时无需访问个人工作记录。

## 工作方式

| 任务 | 处理方式 |
|---|---|
| 起草与重组 | 识别章节和读者，按需使用教材方法。遇到实质不同的写法时，优先按用户指定或授权选择，否则先给短例供选择。同一会话沿用同稿同章节的选择。 |
| 润色与审读 | 润色保留结构，涉及科学含义的修改另列。审读给出位置、影响和建议，区分可直接修改与需查原始记录的问题。 |
| 从数据写结果 | 分清独立个体和重复观测，核对比较条件、验证范围、结局层级和图文一致性。 |
| 转写与投稿文字 | 仅转写时保留原文，期刊差异另列。按当前稿定位报告清单条目，提取可粘贴字段，按指定限额撰写并计数。 |

## 安装

仓库根目录就是技能目录。可以让 Codex 使用 `skill-installer` 从本仓库安装 `scientific-writing`，或在目标目录尚不存在时手动安装：

```bash
git clone https://github.com/jcoctnine/scientific-writing.git ~/.codex/skills/scientific-writing
```

如果设置了自定义 `CODEX_HOME`，安装到其 `skills/scientific-writing` 目录。已有安装时先保留备份，避免覆盖自己的修改。私有仓库需要相应的 GitHub 访问权限。安装后重启 Codex，使其加载新技能。

## 调用示例

```text
$scientific-writing 只润色下面的英文 Methods，保留结构、数据、术语和引用。
```

```text
$scientific-writing 根据下面的真实研究材料起草 Introduction；如果有不同的组织方式，先给我选项。
```

```text
$scientific-writing 检查这段 Discussion 的解释和局限是否与结果对应，先只给修改建议。
```

```text
$scientific-writing 用新版稿和表 2 核对摘要里的样本量、主要结局和比较对象。只列出不一致之处、位置和待查依据。
```

```text
$scientific-writing 按定稿写 3 条英文 Highlights，每条最多 80 个字符含空格，再写 40 词以内的第三人称 eTOC。写法你定，计数放在可复制文本外。
```

研究材料中的事实、结果、文献、完成状态及未知信息应明确提供。缺失材料会列为待补；技能不会把计划写成结果，也不会编造数据或引文。

## 目录

| 文件或目录 | 作用 |
|---|---|
| [SKILL.md](SKILL.md) | 入口、任务识别、方法路由与执行边界 |
| [agents/openai.yaml](agents/openai.yaml) | Codex 界面信息 |
| [references/clusters/](references/clusters/) | 17个方法簇的适用条件与执行建议 |
| [references/evidence-review.md](references/evidence-review.md) | 数据到结论的写法、图文核对、AI 写作残留审读 |
| [references/submission-text.md](references/submission-text.md) | 转写范围、投稿要求、报告清单、标题页、Highlights 与 eTOC |
| [references/writing-options.md](references/writing-options.md) | 不同写法的适用条件与选择流程 |
| [references/source-notes.md](references/source-notes.md) | 教材版本、页码约定、来源问题及跨书差异 |
| [references/sources/](references/sources/) | 四本教材的来源卡与阅读覆盖记录 |
| [books/](books/README.md) | 可持续扩充的分类书库、版本索引与原文归档状态 |

## 教材来源

| 编号 | 教材 | 方法记录 |
|---|---|---:|
| WS | Joshua Schimel, *Writing Science: How to Write Papers That Get Cited and Proposals That Get Funded*, 2012 | 35 |
| AWG | John M. Swales & Christine B. Feak, *Academic Writing for Graduate Students: Essential Tasks and Skills*, 3rd ed., 2012 | 44 |
| WSRA | Margaret Cargill & Patrick O’Connor, *Writing Scientific Research Articles: Strategy and Steps*, 2nd ed., 2013 | 35 |
| SRW | Hilary Glasman-Deal, *Science Research Writing: For Native and Non-Native Speakers of English*, 2nd ed.; 编目2020、版权2021 | 43 |

来源卡是本项目对原书方法的中文概括，保留适用条件、操作步骤、限制与例外，以及书内页码和提取所用 PDF 的物理页码。跨书执行建议属于本项目综合设计，可选写法名称属于整理者归纳；两者均不能反向引用为教材作者原话。

[分类书库](books/README.md)收录现有四本教材的原文PDF、版本信息和方法索引，并支持继续增加新书。仓库维护者已确认获得这四本PDF的公开再分发授权；具体记录见各书目卡。原书权利归各自权利人，本仓库未另行指定开源许可证。

## 验证与边界

- 已通过技能格式、方法编号与覆盖索引、包内链接检查。
- 在独立上下文中用自拟材料测试了五个场景，覆盖结果与结论起草、审读、LaTeX 片段照录、新版报告清单定位、Highlights 与 eTOC 限额。测试仅检查文字交付，未验证真实投稿系统或文件排版。
- 写作建议保留数据、引用、术语、归属和不确定性，不设固定段数、语态比例或引用数量，不将常用结构作为强制模板。
- 教材提供写作方法，研究事实仍须来自作者材料。技能不认证统计分析的有效性，也不承诺发表或引用效果。
