# 项目文档框架（基线仓库）

一套**可复制的文档规则**：输入资料、需求分析、概要设计、原型设计、详细设计、任务卡、分期与优先级，加上结构、命名、版本的约束。

**本仓库不含任何项目文档。** 它是基线，产物在各自的项目仓库里。

---

## 1. 两种仓库

| | 本仓库（基线） | 项目仓库（每项目一个） |
| --- | --- | --- |
| 装什么 | `spec/` 规则 + `spec/templates/` 模板 | 一个项目的 `00-` 到 `90-` 文档 |
| 产物 | 没有 | 全部 |
| 谁读 | 定规则、改规则的人 | 写文档、看文档的所有人 |

**一个项目一个仓库，仓库根就是项目根。** 项目名由仓库名表达，**不再用目录表达**——不存在 `docs/<项目名>/` 这种结构，原因见 `spec/structure/layout-guide.md` §0。

**本仓库不带任何脚本。** 规则是文字，合格与否由人对着 `spec/` 逐条判（各流的 §3 准出表与 §7 清单就是判据）。理由是检查器会把"建议"变成"门禁"，反过来逼人写出只为了过检查而正确的东西。

---

## 2. 生成一个项目仓库

在基线仓库根目录执行：**复制五项只读骨架 + 从模板生成两份必备文件 = 7 项**。没有建仓脚本——这件事一个项目只做一次，手工复制比维护一个脚本便宜。两个平台各一份命令，别混用；**命令里只有项目仓库路径一处要改，基线位置不用填**：源路径全是"当前目录"的相对路径，规则文件里不留任何绝对路径（留一条，骨架复制到每个项目仓库后就是一堆指向作者机器的死路径）。

```powershell
# 在基线仓库根目录执行。只改 $PROJ 一行
if (-not ((Test-Path "AGENTS.md") -and (Test-Path "spec"))) { throw "当前目录不是基线仓库根，先 cd 过去" }
$PROJ = "<项目仓库路径>"                        # ← 唯一要改的一行，例：D:\proj\我的项目
if ($PROJ -like "*<*") { throw "把 <项目仓库路径> 换成真实路径" }
New-Item -ItemType Directory -Force $PROJ | Out-Null
Copy-Item "AGENTS.md","skills-lock.json",".gitignore" $PROJ
Copy-Item "spec",".agents" $PROJ -Recurse
Copy-Item "spec\templates\00-overview.md" "$PROJ\00-overview.md"
Copy-Item "spec\templates\90-decisions.md" "$PROJ\90-decisions.md"
```

```bash
# 在基线仓库根目录执行。只改 PROJ 一行
[ -f AGENTS.md ] && [ -d spec ] || { echo "当前目录不是基线仓库根，先 cd 过去"; exit 1; }
PROJ="<项目仓库路径>"                            # ← 唯一要改的一行，例：../../01-业务项目/我的项目
case "$PROJ" in *"<"*) echo "把 <项目仓库路径> 换成真实路径"; exit 1;; esac
mkdir -p "$PROJ" && cp AGENTS.md skills-lock.json .gitignore "$PROJ/" \
  && cp -r spec .agents "$PROJ/" \
  && cp spec/templates/00-overview.md spec/templates/90-decisions.md "$PROJ/"
```

- **核对点**：目标目录应有 `AGENTS.md`、`skills-lock.json`、`.gitignore`、`spec/`、`.agents/`、`00-overview.md`、`90-decisions.md`（7 项）。多一个 `scripts/` 说明你抄了旧文档，删掉。
- `cp -r` 是**合并覆盖**，不是替换：目标目录里已有骨架项时，会盖掉你在项目里的本地改动。覆盖前先整份备份（`cp -r "$PROJ/spec" "$PROJ/../_spec-backup-$(date +%Y%m%d%H%M)"`）。
- **下一步必须先填项目短码**：`00-overview.md` §1 的「项目短码」（3~8 位大写字母或数字），并把两份文档 front-matter 里的 `<项目>` 换掉。**两份文档的短码与概览 §1 不一致，所有下游编号都是错的**（详见 `spec/naming/naming-guide.md` §3.1）。

> `raw/`、`examples/` **不复制**：前者是外部原件，后者是只读样例，都与单个项目无关。

**然后写决策记录第一行**（照模板里的占位填，别在模板里写死版本）：

| 编号 | 日期 | 类型 | 内容（决定了什么） | 理由 | 影响文档 | 决策人 |
| --- | --- | --- | --- | --- | --- | --- |
| ADR-001 | `<今天>` | 决策 | 采用项目文档框架，基线 `spec` 版本 `<抄 spec/README.md 的 version>` | 各类文档统一落盘与准出 | `—`（或首批要落的 doc_id） | `<决策者>` |

> 目的：三个月后能判断"这个仓库的规则有没有落后于基线"。`影响文档` 不许写"全部"（`spec/workflow/90-decision-guide.md` §6）。

**之后按上游定稿顺序长出后续文档**（下表在**基线仓库根**执行，源就是当前目录的 `spec/templates/`；`PROJ` 沿用 §2 那一行）

| 触发条件 | 动作 |
| --- | --- |
| 开始收集需求材料 | `cp -r spec/templates/05-inputs "$PROJ/"`，`10-digest.md` 改成实际主题（一份来源一份） |
| 确认要写需求 | `cp -r spec/templates/10-requirements "$PROJ/"`，再把 `10-domain.md` 改成实际域名（一个域一份） |
| 需求 `approved` | `cp -r spec/templates/20-outline-design "$PROJ/"` |
| 需求 `approved`（可与上一步并行） | `cp -r spec/templates/25-prototypes "$PROJ/"`；工具目录（`pen/`、`jsdesign/`…）**等第一份原稿落地才建** |
| 需求 `approved` 且有取舍 | `cp spec/templates/60-phasing.md "$PROJ/"` |
| 概要 `approved` | 建 `30-detailed-design/`，一模块一份，模板 `30-detailed-design.md` |
| 详设写到能开工 | 建 `40-tasks/`，一任务一份，模板 `40-task.md`；`topic` 与 `risk` 必须填（执行方据此定目录与审核入口） |

> 不要一次把所有目录建齐。空目录等于假进度，规则明令禁止（`spec/structure/layout-guide.md` §2）。
>
> **缺陷不在这张表里。** 软件缺陷、issue、回归结果在代码仓库登记，本框架不建 `50-问题/`、也不分配缺陷编号（`spec/workflow/README.md` §1 末）。

---

## 3. 升级已有项目仓库

`AGENTS.md`、`spec/`、`.agents/`、`skills-lock.json`、`.gitignore` 这五项在项目仓库里**只读**，基线升版后整份覆盖——但**先备份再覆盖**，不要 `rm -rf` 一把抹掉（项目里哪怕违规的本地改动也是痕迹，抹掉后没人知道改过什么）。

```powershell
# 在基线仓库根目录执行。只改 $PROJ 一行
$PROJ = "<项目仓库路径>"                        # ← 唯一要改的一行，例：D:\proj\我的项目
$BK   = "$PROJ\..\_spec-backup-$(Get-Date -Format yyyyMMddHHmm)"
New-Item -ItemType Directory -Force $BK | Out-Null
Copy-Item "$PROJ\spec","$PROJ\AGENTS.md","$PROJ\skills-lock.json","$PROJ\.gitignore" $BK -Recurse
Copy-Item "AGENTS.md","skills-lock.json",".gitignore" $PROJ -Force
Copy-Item "spec",".agents" $PROJ -Recurse -Force
```

```bash
# 在基线仓库根目录执行。只改 PROJ 一行
PROJ="<项目仓库路径>"                            # ← 唯一要改的一行，例：../../01-业务项目/我的项目
BK="$PROJ/../_spec-backup-$(date +%Y%m%d%H%M)"; mkdir -p "$BK"
cp -r "$PROJ/spec" "$PROJ/AGENTS.md" "$PROJ/skills-lock.json" "$PROJ/.gitignore" "$BK/"
cp AGENTS.md skills-lock.json .gitignore "$PROJ/"
cp -r spec .agents "$PROJ/"
```

**只覆盖这五项，`NN-` 产物一个字都不动。** 覆盖完在基线仓库根执行 `diff -r "$BK/spec" "spec"`，看基线到底改了什么，决定要不要重写受影响的文档。

覆盖完在 `90-decisions.md` **追加**一行（**不要改 ADR-001，决策记录只许追加**）：

| 编号 | 日期 | 类型 | 内容（决定了什么） | 理由 |
| --- | --- | --- | --- | --- |
| ADR-00N | `<今天>` | 变更 | 基线 `spec` 由 `vN` 升到 `vM` | 依赖了新规则 XXX；影响：`REQ-…-010` 的验收口径要重写 |

> **项目名、干系人、项目特有的约定一律不写进 `AGENTS.md`**——写进 `00-overview.md`。这样 `AGENTS.md` 才能被无脑覆盖。

---

## 4. 本仓库内部

```text
doc-spec-framework/
├── README.md            本文件
├── AGENTS.md            工作约定（人与 AI 共用的入口）
├── .gitignore           忽略 raw/ 外部原件与编辑器噪音
├── spec/                规则，入口 spec/README.md
│   ├── CHANGELOG.md     规则集自己的变更账（每次改 spec 加一行）
│   ├── workflow/        工作流索引 + 九条流（05 输入 / 10 需求 / 20 概设 / 25 原型 / 30 详设 / 35 能力契约 / 40 任务 / 60 分期 / 90 决策），一流一文件
│   ├── structure/       东西放哪（本文件 §1 的展开）
│   ├── naming/          命名、编号、front-matter、优先级取值
│   ├── versioning/      版本迭代、评审冻结、旧版去哪
│   ├── tooling/         技能纳管（方法技能与本框架规则的分工）
│   └── templates/       11 份模板（5 个是目录），复制出去再填
├── .agents/skills/      方法技能包（9 个），原样不动
├── skills-lock.json     技能来源与哈希，唯一权威清单
├── examples/            填好的最小样例项目，只读，不复制到项目仓库
└── raw/                 外部参考原件，只读，不复制到项目仓库
```

**改规则**：只改 `spec/`，改完升 `spec/README.md` 的 `version` 与 `last_updated`，在 `spec/CHANGELOG.md` 加一行，并检查 `AGENTS.md` 的路由表是否要同步（`spec/README.md` §落地顺序 第 6 步）。

**改模板**：改 `spec/templates/` 并同步 `spec/templates/README.md`，不要在项目仓库里私自改格式。

---

## 5. 当前状态

| 项 | 状态 |
| --- | --- |
| `spec/` | 已就绪，版本 `18.0.0`（变更见 `spec/CHANGELOG.md`） |
| `.agents/skills/` | 9 个方法技能（需求 2 / 概设 2 / 原型 2 / 详设 1 / 任务 1 / 决策 1），纳管规则见 `spec/tooling/skill-governance-guide.md` |
| `spec/templates/` | 11 份模板（5 个是目录），可复制；`examples/minimal-project/` 有已填好的对照 |
| 脚本 / 门禁 | **没有，且不计划有**（原 `scripts/` 已移出，见本文件 §1 末段） |
| 项目仓库 | 尚无。本仓库不需要有 |
