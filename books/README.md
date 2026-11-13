# 论文写作书库

本目录持续收录论文写作与学术表达书籍。每本书保留稳定编号、版本信息、分类、PDF文件标识和方法提取状态，方便增书与回查来源。

## 当前书目

| 书籍 | 主分类 | 年份说明 | 已有方法记录 | PDF状态 |
|---|---|---|---|---|
| [Writing Science](research-writing/ws-2012/README.md) | 科研论证与论文写作 | 2012 | 35条 | 本地归档，全文未公开 |
| [Writing Scientific Research Articles](research-writing/wsra-2e-2013/README.md) | 科研论证与论文写作 | 2013 | 35条 | 本地归档，全文未公开 |
| [Academic Writing for Graduate Students](academic-english/awg-3e-2012/README.md) | 学术英语与表达 | 2012 | 44条 | 本地归档，全文未公开 |
| [Science Research Writing](academic-english/srw-2e/README.md) | 学术英语与表达 | 编目2020，版权2021；保留两个年份，不视为不同版次。 | 43条 | 本地归档，全文未公开 |

四本书合计已有157条方法记录；原有17个方法簇保持不变。完整书目见 [catalog.json](catalog.json)，教材提取边界见[来源说明](../references/source-notes.md)。

## 目录与文件

```text
books/
  README.md
  catalog.json
  research-writing/       科研论证与论文写作
    ws-2012/
    wsra-2e-2013/
  academic-english/       学术英语与表达
    awg-3e-2012/
    srw-2e/
```

每本书目录内的 `README.md` 为公开书目卡；`source.pdf` 为对应的本地原文。当前四本教材的公开再分发授权尚未确认，PDF未发布到GitHub，现有 `.gitignore` 继续忽略PDF。`catalog.json` 的 `pdf: null` 明确表示仓库未提供全文；`local_pdf` 仅给出本地归档相对路径，不是下载链接。

## 增加一本书

1. 选择最合适的主分类，建立稳定的 `book_id` 和书目目录；可增加标签，确有需要时再新增主分类。
2. 在 `catalog.json` 增加题名、作者、版次、年份、分类、标签、目录及已知授权状态。新版本建立独立记录，避免沿用旧版页码。
3. 有本地PDF时记录相对路径、页数、字节数和SHA-256；公开上传全文前确认其开放许可、公共领域状态或再分发授权，并在书目卡记录依据。未上传时 `pdf` 保持 `null`。
4. 更新本页书目表。尚未提取方法时将 `source_cards` 设为 `null`，`source_cards_count` 设为 `0`，`method_status` 设为 `not_extracted`。
5. 需要把新书用于技能时，再提取相关方法、保留页码和例外、审阅后接入合适的方法簇；书目收录本身不等于方法已经启用，也不触发全书默认加载。

`year` 记录现有来源确认的年份；SRW采用编目年份2020，并在 `year_note` 保留版权年份2021。`page_count` 指所归档PDF的物理页数，不能替代书内印刷页码。
