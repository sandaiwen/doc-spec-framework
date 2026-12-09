---
doc_id: AST-<项目>-000
title: 附件台账
version: 1.0.0
status: draft
updated: <YYYY-MM-DD>
author: <项目负责人>
upstream: []
---

# <项目名> 附件台账

> 本表是 `assets/` 里每一个二进制附件的**身份证**。附件本身加不了 front-matter，身份只能由这张表给。
> 正文引用附件写编号（`见 AST-xxx-001「客户验收单」`），**不写"见附件"**——"附件"两个字三个月后没人知道指哪个文件。
> 规则见 `spec/naming/naming-guide.md` §2.8、`spec/structure/layout-guide.md` §4。

---

## 1 台账

| doc_id | 文件名 | 版本/日期 | sha256（前 12 位） | 来源 | 被谁引用 |
| --- | --- | --- | --- | --- | --- |
| AST-<项目>-001 | | | | | |

**四列必填**：`doc_id`、`文件名`、`sha256`、`来源`。引用列为空表示"没人用它"——没人用的附件应当删掉，别囤。

---

## 2 怎么算 sha256

```powershell
# Windows PowerShell
Get-FileHash "assets\20261116-客户验收单.pdf" -Algorithm SHA256 | Select-Object -ExpandProperty Hash
```

```bash
# bash / Git Bash
sha256sum "assets/20261116-客户验收单.pdf"
```

取**前 12 位**填表即可（够判"这份文件被换过没有"）。

---

## 3 约束

1. **文件名保持原样**，不按本框架的命名规则改写、不加日期前缀（客户对不上）。身份靠 `doc_id`。
2. **同一路径内容变了**而本表没改 → 视为违规：要么是文件被换（改内容必改表行并升 `version`），要么是有人手改了附件。
3. **单份 > 5 MB** 不放仓库：文件放共享盘/对象存储，本表 `来源` 列写地址，文件名照写。
4. **原型的原稿不进这里**（进 `25-prototypes/<tool>/`，见 `layout-guide.md` §4）。
5. **签字/交付的 PDF 快照**放 `assets/baseline/`，命名 `<doc_id>-v<版本>-<YYYYMMDD>.pdf`，同样在本表登记一行。

---

## 4 修订记录

| 版本 | 日期 | 类型 | 变更内容（改了哪些章/条） | 影响的下游 | 批准人 |
| --- | --- | --- | --- | --- | --- |
| 1.0.0 | | 初稿 | 首版 | — | |
