# CHANGELOG

> 版本治理：权威源 = `SKILL.md` frontmatter `version`；`config.json.version` 由 `sd_cli validate` 第 13 项机器校验，
> `_meta.json.version` 不在该检查扫描域内 → **必须人工同步**（本次已同步，见下方 2.0.0 条目）。
> 每次改 description 的触发词，必须同改 `triggers`（`triggers` 是宿主召回副本，属旁路字段）。

## 2.0.0 — 更名 + 结构手术 + 脚本增强

- **命名对齐（P0）**：`name` 由 `deep-search` 改为 `deep-research`，与目录名 / `config.json.slug` / `_meta.json.slug` 四处一致；
  中文一律「深度检索」，触发别名保留旧口语「深度搜索 / deep search」（历史兼容，用户已习惯）。
- **`_meta.json` 已同步**：`version` 1.0.0 → 2.0.0（宿主平台写入位，机器门禁扫描不到，人工同步并留痕）。
- **为什么是 2.0.0**：name/slug 更名 + 目录结构重构 + 输出前缀与产出 tag 变更，对既有用户属破坏性变更（SemVer 应升主版本）。
- **主文件瘦身（P1）**：SKILL.md 297 行 → ≤190 行。「用户上下文层 / 历史对话检索 / 学习闭环 / 排障 FAQ」四块下沉 references，
  主文件只留路由表与强路由指针。
- **references 分层（P1）**：`retrieval.md` 15KB 整份读 → 拆为 `retrieval-playbook.md` / `retrieval-backends.md` / `external-search.md` 三份按需加载；
  新增 `README.md` 索引（含体量列）；8 份参考件全部补齐四键 frontmatter（加载条件 / 核心主题 / 命中标签 / 不回答）。
- **外部检索单一事实源**：原先 SKILL.md 与 `retrieval.md` 第八节重复定义外部子流 → 合并下沉至 `external-search.md`，主文件只留 5 条红线。
- **新增三脚本（P2）**：
  - `scripts/init_report.py` — 报告骨架生成（算日期 / slug、建目录、填占位符），`--dry-run` 零写入；
  - `scripts/check_delivery.py` — 交付自检（只读）：占位符 / 条件块 / `[外]` 附 URL / 源数 / 旧名残留；
  - `scripts/check_learnings.py` — learnings 校验（只读）：七字段 / 日期 / 隐私正则 / 重复主题。
- **learnings 落点挪出 `references/`（P2，修 L-3 根因）**：新落点 `state/learnings.md`。
  旧落点 `references/learnings.md` 处在「agent 只读、按需加载」语义下却被 phase 10 要求写入（违 R8/DP-219），
  这是该闭环两年零条目的机制解释。`state/` 仍随包走、仍被 SKILL.md 引用，故不产生孤儿引用。
- **门禁 #20/#21/#22 从空跑转真跑**：此前三条 AST 检查因零脚本全部「无 scripts 可扫」而 PASS；加脚本后这三项才真正有了扫描对象。
- **⚠️ #22 对 `scripts/check_delivery.py` 不构成证据（假绿灯，显式留痕）**：该文件的 ERROR 文案里「报告」出现多次，
  而 `validate_skill.py` 的 DP-219 豁免词（报告 / 缓存 / 产物 / 落盘 / 写至 / 写盘）是**全文子串命中**——
  命中即给整文件发写豁免，故往它里面注入 `open(...,'w')` 门禁仍 PASS（同一夹具注入 `check_learnings.py` 则被抓，exit 2）。
  结论本身碰巧正确：check_delivery.py 运行时确为只读（运行前后 md5 不变、只读路径零写入，由 skill-tester 实测），
  但**请以实测为准，勿默认 #22 已覆盖**。根治属上游 skill-designer（豁免词应改为模块级显式声明），不在本 skill 范围内，已上报。
- **可移植性（P2）**：移除 SKILL.md 中硬编码的个人生态 skill 名（Q8 中性化）；补齐外部依赖三件套（依赖名 + 缺失时处置 + 验证命令）。
- **孤儿引用标注**：工作区记忆路径改为明确标注「运行时生成，可能不存在」，两套门禁同时满足。
- **新增 `scripts/evals.json`**：15 条触发用例（正例 11 / 负例 4）。回归命令为直调
  `run_evals.py <skill目录>`（**`sd_cli evals <目录>` 不存在**，实测 `unrecognized arguments` exit 2；
  `sd_cli evals` 不带目录只跑 skill-designer 自身）。用例集含**自指期望**，全绿不等于真实触发准确率，见文件内 `assertion_caveat`。
- **旧 tag 兼容**：新产出用 `deep-research-report`；旧 tag `deep-search-report` 保留为历史别名，检索时两个都认。

## 1.2 — 深度检索（旧名 deep-search）

- 引入用户上下文层 / 历史对话检索 / 学习闭环 / 排障 FAQ（本轮已下沉 references）。
- 交付形态稳定为 md 底稿 + 单文件 HTML 报告。

## 1.0 — 初版

- 资料检索基本闭环：查找 → 判断 → 交付。
