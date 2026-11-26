# Antigravity Swarm Orchestration

面向 Antigravity `/swarm` 多代理并行协作的全局降本编排 Skill。它按任务规模选择最小编组拓扑，用「合批 vs 纯净」原则隔离脏活、机械执行与高含金量决策，按配额池与能力档位分配模型，并在波次与复测边界及时销毁重建，避免上下文滚雪球烧光额度。

[English](README.md) · [简体中文](README.zh-CN.md)

## 为什么需要这个 Skill

不做约束的 Swarm 通常会在几个固定环节快速烧光配额：

- 让旗舰模型（`Neon High` / `XHigh`）直接翻大日志、扫目录或核对 JSON，在真正决策前就先塞满数万噪点 Token。
- 把编译、脚本执行、全量日志阅读和视觉验收全塞给同一个高档模型 `verifier`，单轮跑出 80 到 100 轮，占掉单个 5 小时配额池的 35% 到 40%。
- 返工复测时继续复用同一个 `verifier` 会话，每轮重复重传旧报错与旧截图，既产生上下文平方级输入开销，又导致模型被旧日志锚定。
- 单个 Coder 扛完跨层大需求（100+ 轮），把后端上下文一路带进前端，后半程边际成本翻倍且注意力下降。
- `monitor` 在短任务里常开、挂在高档模型上或跨里程碑不重启，90 到 100+ 轮静默轮询会悄悄吃掉 10% 以上的额度。
- 将周配额池模型（如 Claude Opus）拖入长轮次实机调试或大日志阅读，单次会话就可能打空 7 天额度。
- Coordinator 亲自下场读大文件或跑构建，导致主对话窗口膨胀，后续每轮用户交互都要为冗余上下文付费。

本 Skill 将多轮实战验证过的**「合批 vs 纯净」**分工体系沉淀为通用协议，并按任务轻重分级，避免在轻量调研或短任务中过度编排。

## 包含内容

- [`SKILL.md`](SKILL.md)：Coordinator 在 `/swarm` 会话中按需加载的 5 步编排主协议。
- [`references/role-briefs.md`](references/role-briefs.md)：各角色（`scout-ops`、`architect`、`coder`、`runner`、`judge`、`consultant`、`monitor`）可直接套用的 Brief 模板与成本反模式对照表。

## 核心架构

### 1. 按任务规模选择 3 档拓扑

只起当前任务真正需要的角色，不默认上满全套编组。

| 拓扑档位 | 适用场景 | 启用角色 |
| :--- | :--- | :--- |
| Light / Research（轻量/调研） | 代码库摸底、只读审计、文档评审、单兵或 2 人短活（< 3 分钟） | Coordinator + `scout-ops` 和/或 1–2 名 Workers + 可选 Fresh Judge |
| Standard Build-Verify（标准构建验收） | 需编译、单测或界面回归的多文件功能开发/缺陷修复 | Coordinator + 可选 `scout-ops` + 2–3 名 Builders + `runner` + Fresh Judge（仅当 ≥ 2 名并行 Coder 或长跑实机时开 `monitor`） |
| Full Milestone（完整里程碑） | 跨模块版本推进、跨层大型重构或长时自治冲刺 | Coordinator + `scout-ops` → 用完即毁 `architect` → Wave 1/Wave 2 Builders + `runner` + Fresh Judge + `monitor`（+ 按需 Surgical Consultant） |

### 2. Workspace 隔离决策规则

- 只读角色（`scout-ops`、`architect`、`judge`、`monitor`）统一使用 `workspace:"inherit"`。
- 并行写入默认使用 `workspace:"share"`（git worktree），每个 Worker 独立修改和构建；销毁前必须先合入或落地其改动。
- 仅当 worktree 不可用或过重时（非 Git 仓库、Windows 下深层目录触发 `MAX_PATH` 限制、巨型未跟踪缓存目录、单端口/构建守护进程锁竞争）回退为 `workspace:"inherit"`，并强制执行三条规则：文件所有权零重叠、热点共享文件（注册表、依赖清单、共享语言文件）单人独占、构建与测试统一交由 `runner` 串行执行。

### 3. 「合批 vs 纯净」角色与模型分工

在活跃 `/swarm` 中派活前先用 `swarm(action:"models")` 核对可用模型。默认映射基于两类配额池特征：Gemini 全系共用约 5 小时滚动池（靠「按角色降档 + 剪断长上下文」省额度）；Claude 与 GPT-OSS 属于独立约 7 天周池且消耗快（严格限定 1–3 轮高杠杆外科手术式咨询）。

| 角色 | 默认模型（备选） | 合批还是纯净？ | 具体职责、轮次上限与生命周期 |
| :--- | :--- | :--- | :--- |
| Coordinator | `Gemini 4 Neon (High)` | 极薄调度窗口 | 只作用户对话、拍板与汇总；读源码、写代码、编译、测试、文档全部委派 |
| 脏活合批工 `scout-ops` | `Gemini 4 Hydrogen (Low)` | **可合批，用完即 `kill`** | 专吃脏数据：翻大 log 抽最后 30–50 行报错、`rg` 定位行号、查文档/目录现状、验 JSON/哈希。一次合批只吐约 25 行干货给上级模型，严禁让 `Neon`/`XHigh` 直接读大日志 |
| 纯洁决策工 `architect` | `Gemini 4 Neon (High)`（`Hydrogen XHigh`） | **绝对纯洁，短平快即 `kill`** | **10–18 轮**：只吃 `scout-ops` 干货 + 冻结规范 + 关键代码切片，产出冻结契约与零重叠任务卡落盘后立刻 `kill`，再起 Builders |
| 纯洁编码工 `coder-1..N` | `Gemini 4 Hydrogen (High)` | **按文件包与波次保持纯洁** | 零重叠文件包，单人严格控在 **40–55 轮**内；跨层大需求拆 Wave 1 / Wave 2，Wave 1 编完即 `kill`，不把后端上下文带进前端 |
| 机械执行复用工 `runner` / `test-runner` | `Gemini 4 Hydrogen (High)`（或 `Medium`） | **单版本内合批复用** | 同一个版本的「编译门禁 → 全量构建 → 跑 E2E/测试脚本 → 截新图 → PASS 后发版/更新文档/校验脚本/本地 commit」由这 1 个 session 扛完（控在 **40–55 轮**内，日志只留尾段），不必拆 4 个 session；仅在返工超 ~60 轮时换新 |
| 纯洁裁决工 `judge` / `judge-verifier` | `Gemini 4 Neon (High)`（`Hydrogen XHigh`） | **绝对纯洁，每轮新建即 `kill`** | **3–8 轮**：只吃 `git diff` 摘要 + `runner` 报错尾段 + 新截图，给出二元裁决立刻 `kill`；二轮复测必新建 `judge-r2`，绝不复用旧上下文 |
| 巡检 `monitor` | `Gemini 4 Hydrogen (Low)` | **按需开关** | 单兵短活（< 3 分钟）不开；仅在 **≥ 2 名并行 Coder** 或长跑构建/实机时开启，暂停或版本收口第一时间 `kill` |
| 外科咨询顾问（按需） | `Claude Opus 5.5 (High)` | **绝对纯洁，1–3 轮即 `kill`** | 仅用于高杠杆 UI/交互评审或关键架构权衡；只喂精选截图/摘要，严禁跑长轮次调试或读大日志 |

## 安装方式

### 全局安装（对本机所有工作区生效）

**Windows（PowerShell）：**

```powershell
git clone https://github.com/Mekathun/antigravity-swarm-orchestration.git "$HOME\.gemini\config\skills\swarm-orchestration"
```

**macOS / Linux：**

```bash
git clone https://github.com/Mekathun/antigravity-swarm-orchestration.git ~/.gemini/config/skills/swarm-orchestration
```

### 单仓库安装（仅当前项目生效）

```bash
git clone https://github.com/Mekathun/antigravity-swarm-orchestration.git .agents/skills/swarm-orchestration
```

### 更新

```bash
git -C ~/.gemini/config/skills/swarm-orchestration pull
```

Antigravity 会自动发现全局与工作区下的 Skill。下一次在 `/swarm` 会话中编排任务，或明确要求规划 Swarm 角色与预算时，Agent 会自动按需加载 `swarm-orchestration`。

## 配套项目

建议配合 [antigravity-swarm-cost-monitor](https://github.com/Mekathun/antigravity-swarm-cost-monitor) 使用，在 Antigravity 侧栏实时监控每个 Swarm / Worker 的 Token 与成本占比、多模型明细、当前会话上下文窗口占用以及 Gemini / Claude 实时配额表盘。

## 许可证

[MIT](LICENSE)
