---
version: 12.0.0
last_updated: 2026-12-09
---

# templates —— 模板清单

**用法只有一种：复制到项目仓库根目录，再改名、再填。** 禁止在模板文件本身里填内容。

仓库怎么建、规则怎么复制，见 `README.md` §2；本页只管**产物从模板长出来的那一步**。

---

## 一、清单

路径都相对于**项目仓库根**（仓库根就是项目根，没有 `docs/<项目名>/` 这一层）。

| 模板 | 复制到 | 要不要改名 | 数量 |
| --- | --- | --- | --- |
| `00-overview.md` | `00-overview.md` | 不用 | 一项目一份 |
| `05-inputs/`（**整个目录**） | `05-inputs/` | `10-digest.md` 要改名 | 台账 + N 份整理稿 |
| `10-requirements/`（**整个目录**） | `10-requirements/` | `10-domain.md` 要改名 | 总览 + N 份分册 |
| `20-outline-design/`（**整个目录**） | `20-outline-design/` | 不用 | 总览 + 4 份分册（按档位增减，见 §1.1） |
| `25-prototypes/`（**整个目录**） | `25-prototypes/` | 不用 | 总览 + 按工具分的目录 |
| `30-detailed-design.md` | `30-detailed-design/M<nn>-<module-slug>.md` | **要** | 一模块一份 |
| `35-capability-contract.md` | `35-capability-contracts/<nn>-<capability-slug>.md` | **要**（改名 + 建上级目录） | 一能力一份，3～12 份 |
| `40-task.md` | `40-tasks/T-<nnn>-<verb-phrase>.md` | **要** | 一任务一份；`topic` 与 `risk` 必须填 |
| `60-phasing.md` | `60-phasing.md` | 不用 | 一项目一份 |
| `90-decisions.md` | `90-decisions.md` | 不用 | 一项目一份 |
| `assets/00-assets.md` | `assets/00-assets.md` | 不用 | 有二进制附件时才建（`assets/` 默认不建） |

**清单共 11 条（5 个目录 + 6 个单文件）**，改动清单必须同步本节与 `spec/README.md`。

> 目录型的 5 个是 `05-`/`10-`/`20-`/`25-`/`assets/`；单文件的 6 个是 `00-`/`30-`/`35-`/`40-`/`60-`/`90-`。**`35-capability-contracts/` 是"单文件模板长出一个目录"**——模板只有一份 `35-capability-contract.md`，复制时建 `35-capability-contracts/` 并按能力清单逐份改名，与 `30-detailed-design.md` 长出 `30-detailed-design/` 是同一个动作。

**索引不是模板**：`40-tasks/00-index.md` 是活表，由各任务卡的 front-matter 汇总而来，**不复制空白版**——第一次建该目录时按 `spec/templates/40-task.md` 的同名说明手写表头。

### 1.1 目录型模板的内部分册

`05-inputs/`：

| 文件 | 用途 | 怎么处理 |
| --- | --- | --- |
| `00-sources.md` | 来源清单、可信度、取用范围 | 直接用 |
| `10-digest.md` | 一份来源的整理稿骨架 | **复制成实际主题（英文 kebab，`topic-slug`）**：`10-gateway-reference.md`、`11-requirement-outline-ai.md`…每份一份，原文件删掉 |

**开源项目的源码不进这个目录**，只记 `repo + commit`（`structure/` §2.4）。

`10-requirements/`：

| 文件 | 用途 | 怎么处理 |
| --- | --- | --- |
| `00-overview.md` | 入口与总账 | 直接用 |
| `10-domain.md` | 功能域分册的骨架 | **复制成实际域名（英文 kebab，`domain-slug`）**：`10-protocol-adapter.md`、`11-smart-routing.md`…每域一份，原文件删掉 |
| `50-nonfunctional.md` | 性能、IO、数据、故障、合规 | 直接用 |
| `60-environment.md` | 设备、软件、外部接口、部署 | 直接用 |

`20-outline-design/`：`00-overview.md`、`10-architecture.md`、`20-interfaces.md`、`30-data.md`、`40-runtime-errors.md` 五份都直接用；模块超过 10 个时才另建 `M<nn>-<module-slug>.md`。

> **"五份都直接用"不等于"五份都必须建"**：按 `workflow/README.md` §0.2 的档位判——重档五份全建；中档至少 `00-overview` + `10-architecture` + `20-interfaces`，**有持久化数据就必须加 `30-data`**；`40-runtime-errors` 无外部依赖时可省，省了在 `00-overview` 写"不适用，原因：…"。**只建两份一定不合规**（没有接口设计，详设无从下手）。

`35-capability-contracts/`：模板只有 `35-capability-contract.md` 一份单文件，建成目录后按 `00-overview.md` §1.1 能力清单逐份改名（`01-order-submit.md`、`02-stock-check.md`…）。**序号与清单逐字一致，定了不改**（`naming/` §2.9）。清单里没有的能力不许先建文件——先建文件再补清单，必然出现"目录里 6 份、清单里 5 行"。

`25-prototypes/`：只有 `00-overview.md` 一份是模板。**工具目录不预建**（`pen/`、`jsdesign/` 等），第一份原稿落地时才建，名字用工具的产品标识（`naming/` §1）。预建空工具目录会让人以为"这里已经有原稿了"。

---

## 二、按顺序长出来，不要一次建齐

| 顺序 | 动作 | 触发条件 |
| --- | --- | --- |
| 0 | `cp -r 05-inputs` | 开始收集需求材料时（常常早于建仓库） |
| 1 | `cp 00-overview.md` + `cp 90-decisions.md` | 建仓库即可，这两份永远该有 |
| 2 | `cp -r 10-requirements` | 确认要写需求时 |
| 3 | `cp -r 20-outline-design` | 需求 `approved` 之后 |
| 4 | `cp -r 25-prototypes` | 需求 `approved` 之后，可与第 3 步并行 |
| 5 | `mkdir 30-detailed-design` + 每个模块一份 | 概要 `approved` 之后 |
| 5b | `mkdir 35-capability-contracts` + 每个能力一份 | 相关详设 `approved` 之后、**实施开始之前**；初版 `draft` 即可，不阻塞第 6 步 |
| 6 | `mkdir 40-tasks` + 每任务一份 | 详设写到能开工之后 |
| 7 | `cp 60-phasing.md` | 需求 `approved` 且需要取舍时（通常在概设同期） |

**禁止先把条目建齐再填。** 空目录、空文件、空分册等于假进度：决策者看到目录齐全，会以为文档也齐全了。

**想看"填完长什么样"**：读 `examples/minimal-project/`（基线仓库里，只读）。它是**对照件，不是模板**——不要复制它的内容，也不要把它搬进项目仓库；它展示的是"一份合规文档的粒度"，不是"这个项目的答案"。

---

## 三、填写约定

1. **front-matter 四项必填**：`doc_id`、`version`、`status`、`updated`。缺一项即视为草稿，不得被下游引用。
2. **每章标题后的 `>` 引用块是填写说明，填完请删除。**
3. **`（待填）` 必须处理**：填内容 / 写"不适用，原因：…" / 写"待确认（责任人、期限）"。**不许留 `TODO`、`待定`、`xxx`。**
4. **`00-overview.md` 是唯一状态代表**：分册自己的 `status` 只表示这份分册可用；整本是否定稿，只看总览。
5. **索引表与分册必须同源**：需求总览的 §4 索引表、概要总览的 §2 承接表，条目数必须与分册内容一致。不一致就是没写完。
6. **每份文档末尾的「修订记录」字段不得增减**（版本/日期/类型/变更内容/影响的下游/批准人）；**「评审结论」必须带版本列**。规则见 `versioning/doc-version-guide.md` §3、§4——版本迭代是设计的常态，不是异常。
7. **模板里不放示例内容**，避免被当成真实需求抄进去。示例只出现在填写说明里。
8. **只填设计态内容。** 不写"已实施""已验收""当前批次""进度 __%"，也不贴日志与截图；指向上游只写 `issue:` 或 commit 号。判据见 `spec/workflow/README.md` §0.1。
9. **原料不是需求。** `05-inputs` 里可以写"某开源项目这么做""AI 整理的大纲这样讲"，但 `R-xxx` 必须自己给出验收口径；标 `未确认` 的不得进 `20-` 与 `60-`。
10. **优先级只用 `P0`~`P3`**（`naming/` §4.1）。不写"必须 / 应该 / 可以"，也不写"高 / 中 / 低"。
11. **非功能需求也给 `R-` 号**（`50-nonfunctional.md` 每张表带编号列），并进 `00-overview.md` §4 索引——否则它进不了分期、拆不出任务。
12. **任务卡的 `topic` 与 `risk` 不许空着**：`topic` 填执行方的模块/领域名（`orders`、`auth`），`risk` 没命中写 `[]`。这两项是执行方**无法自己补**的信息——它决定计划落哪个目录、要不要走审核（`workflow/40-task-guide.md` §2.5、§2.7）。

---

## 四、模板与规范的对应

模板只管"骨架长什么样"，**"写到什么程度算完"在 `workflow/` 下对应那一份的 §3 准出条件里**。
两份都要看：照模板写，按准出条件验收。

**注意两套 front-matter 不要混用**：

| 谁 | 必填字段 | 定义在哪 |
| --- | --- | --- |
| `spec/` 下的规范文件（含本目录的 README） | `version`、`last_updated` | `spec/README.md` §文件与格式约定 |
| 复制出去的项目文档（含各分册） | `doc_id`、`version`、`status`、`updated` | `spec/naming/naming-guide.md` §4 |

**模板改了要升本文件与 `spec/README.md` 的版本**；项目仓库里的产出不会跟着变——它们是副本，按需手工同步。
