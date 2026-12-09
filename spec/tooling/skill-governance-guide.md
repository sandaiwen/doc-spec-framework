---
version: 5.0.0
last_updated: 2026-12-09
---

# 方法技能（Skill Governance Guide）

本文管：**装哪些技能、装在哪、怎么装、升级与移除、以及技能与本仓库规范冲突时听谁的**。
本文不管：技能内部的方法论（那是技能自己的正文）、产物落盘位置（`structure/layout-guide.md`）、准出条件（`workflow/<NN>-*-guide.md`）。

---

## 0. 门槛：什么时候需要技能

技能提供的是**方法**——"怎么写才够好"。规则的**唯一来源是 `spec/`**，不是技能。两者分工：

| 你需要的是 | 去哪儿 |
| --- | --- |
| "这份需求必须包含哪几节、什么状态才算定稿" | `workflow/10-requirement-guide.md` |
| "怎么把一句模糊的想法问成一条可验收的需求" | 技能 `specify` / `clarify` |
| "文档放哪、叫什么、front-matter 填什么" | `structure/`、`naming/` |

**判断标准**：技能教的是**手艺**（怎么问、怎么写、怎么查漏），spec 定的是**契约**（必须有什么、什么算完）。一件东西同时出现在两边，就是重复，必须删掉一份。

---

## 1. 装在哪，谁维护

| 位置 | 内容 |
| --- | --- |
| `.agents/skills/<name>/` | 技能包本体，一技能一目录，**原样不动** |
| `skills-lock.json`（仓库根） | 来源、路径、内容哈希、安装方式——**唯一权威清单** |

- 二者都在**基线仓库**维护；项目仓库从基线**整体复制**这两项，与 `AGENTS.md`/`spec/` 一样只读。
- **只有登记在 `skills-lock.json` 里的技能受保护**。手工塞进 `.agents/skills/` 的目录，会在下次 `add` 时被当成无主目录清掉。
- 技能的 `SKILL.md` **一个字都不改**（改了哈希失效、下次 `update` 被覆盖、还多出"spec 一份技能一份"的第二来源）。要表达本项目的做法，写进 `spec/`。

---

## 2. 当前清单（9 个，全部来自 `ericrisco/rsc-harness`）

| 技能 | 补的是哪一环 | 对应本框架产物 |
| --- | --- | --- |
| `specify` | 意向 → WHAT/WHY：先复述再给最强反对意见、只问"换答案会改变契约"的问题、非目标先写、验收标准用 Given/When/Then | `10-requirements/` |
| `clarify` | 定稿前查漏：逐条过缺口清单，一次只问一个、先给自己的建议；只问会改变产物的，其余记为假设 | `10-requirements/` |
| `plan` | 规格 → 技术蓝图：架构、契约、数据流、测试策略、顺序与风险；只到结构层，不写框架语法 | `20-outline-design/` |
| `api-design` | 接口契约：资源与 URL、REST vs GraphQL、版本策略、单一错误信封（RFC 9457）、分页、幂等 | `20-outline-design/` 接口分册 |
| `ux` | 流程先于界面、每屏五问（我在哪/这是什么/能做什么/刚发生了什么/下一步）、**每个状态都要设计**（空、加载、错、离线、无权限、数据过多） | `25-prototypes/` |
| `design` | 视觉方向：从一个具体主题里取出方向、用真实图片、在浏览器里验证而不是嘴上描述 | `25-prototypes/` 视觉段 |
| `error-handling` | 异常设计：错误分类、重试/退避/超时、熔断、用户可见消息与运维日志分开 | `30-detailed-design/` 异常章 |
| `tasks` | 把方案切成有序任务：每条带"覆盖哪条验收判据"、风险档、依赖、可并行标记 | `40-tasks/` |
| `decision-records` | ADR：促成决策的上下文、权衡过的候选、决定、正反后果；被推翻只追加不改旧行 | `90-decisions.md` |

**已知缺口**：没有对口的公开技能覆盖 `05-inputs`、`60-phasing`，以及"详细设计"除异常外的模块级契约/事务/边界部分。这三处只靠 `workflow/` 的判据 + `templates/` 的骨架，不要为了凑齐而硬装一个无关技能。

---

## 3. 唯一安装方式

```bash
npx skills add ericrisco/rsc-harness -s specify -s plan -a amp --copy -y
```

- `-s` **必须重复写**，逗号分隔的 `--skill a,b` 会被当成一个技能名而报"找不到"。
- `-a amp` 才落到 `.agents/skills/`；`--copy` 才复制实体（不加就变符号链接，Windows 上还常失败）。
- 多个技能装在一条命令里，最后一次性核对：`.agents/skills` 的目录数 == `skills-lock.json` 的条目数。
- **执行 `add` 之前先备份**到仓库外的 `_skills-backup/<日期>/`——`add` 会清理不在 lock 里的目录，过去已因此丢过两次。

---

## 4. 升级与移除

```bash
npx skills update specify -y     # 升到上游最新；升完重新核对目录数与条目数
npx skills remove -s analyze -a amp -y
```

**`remove` 不保证清理干净**：本仓库实测它会报"removed 1"，但目录仍在、lock 条目仍在。移除必须做两件事并核对：

1. 删目录 `.agents/skills/<name>/`
2. 删 `skills-lock.json` 里对应条目

二者不一致时，`experimental_install`（`npx skills install`）会按 lock 重建缺失的目录，或被多出的目录误导。

---

## 5. 冲突处理：spec 永远赢

技能是按它自己的仓库写的，正文里带着**别的项目的路径、别的阶段机、别的命令行**。在本框架里，下面这些**一律不生效**，按右列执行：

| 技能里写的 | 本框架里按这个来 |
| --- | --- |
| `02-DOCS/wiki/sdd/specs/<slug>.md` | `10-requirements/`（分册规则见 `workflow/10-requirement-guide.md`） |
| `02-DOCS/wiki/sdd/plans/<slug>.md` | `20-outline-design/` |
| `02-DOCS/wiki/decisions/`、`docs/adr/` | `90-decisions.md`（ADR-xxx，一文件一份） |
| `02-DOCS/wiki/brand/`、`DESIGN.md` | `25-prototypes/00-overview.md` 的视觉段 |
| `02-DOCS/wiki/sdd/progress/<slug>.md` | **不入库**（执行态记录，判据见 `workflow/README.md` §0.1） |
| `constitution.md` | `spec/` 本身——不要再造一份项目"章程" |
| `npx @ericrisco/rsc spec gate`、`rsc risk`、`rsc review ledger` | **不执行**；对应要求回到 `spec/` 各文件的准出表与检查清单 |
| 阶段机 `constitution → specify → clarify → plan → tasks → analyze → implement → verify → ship` | 顺序以 `workflow/README.md` §1 为准；技能只在该阶段内提供写法。`implement`/`verify`/`ship`/`review` 属执行态，本框架**不装也不用** |

一句话：**技能的阶段不是我们的状态机，技能的文件名不是我们的编号。**

**这一条没有机器兜底，靠审阅时看**：技能正文里的外来路径一旦被照抄进项目文档（`02-DOCS/`、`docs/adr/`、`rsc …` 命令），评审就要拦下来——它们在本框架里指向不存在的位置。

---

## 6. 禁止事项

1. **禁止修改 `SKILL.md` 做"本地化"**。哈希失效、下次 update 被覆盖。路径/阶段差异用 §5 的映射表消化。
2. **禁止把技能里的清单、表格、判据抄进 `spec/`**。抄进来就是第二来源，必然漂移。
3. **禁止在项目仓库里执行 `add` / `update` / `remove`**。技能只在基线维护，项目仓库只读复制。
4. **禁止手工放置技能目录**。没进 `skills-lock.json` 的技能不算安装，且会被清理。
5. **禁止安装执行态技能**（提交、部署、跑测试、验证、评审流水线一类）。本框架只记录设计态文档，不记录执行。
6. **禁止因为"技能这么写"就改本框架的目录或编号**。先后关系固定：spec 定规则，技能提供方法。

---

## 7. 检查清单

- [ ] `.agents/skills` 的目录数 == `skills-lock.json` 的条目数
- [ ] 每个目录都在 lock 里有 `source` / `sourceType` / `skillPath` / `computedHash` / `installMode`
- [ ] 没有任何 `SKILL.md` 被改过（`npx skills list` 不应报 modified）
- [ ] 新装/升级前做过 `_skills-backup/<日期>/` 备份
- [ ] 装进来的技能不与 §6 第 5 条冲突
- [ ] 项目仓库里的 `.agents/`、`skills-lock.json` 与基线一致（未擅自增减）

---

## 8. 信条

**技能让 "怎么写得好" 有据可依，spec 让 "什么算写完" 只有一个答案。**
