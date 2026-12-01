---
加载条件: "运行态产物（程序写入，不给文档读）—— phase 0 由 agent 读取作为先验，phase 10 由 agent 追加条目；何时加载/怎么写见 references/learnings-loop.md"
核心主题: "检索方法学的长期先验：触发 Query、歧义坑点、消解方式、口语→规范映射"
命中标签: [learnings, 先验, 经验沉淀, 别名映射]
不回答: "本文件是数据文件不是说明文档；规则见 references/learnings-loop.md"
---

# deep-research 检索学习日志（learnings）

> **运行态产物**：本文件由 phase 10 追加写入（不是一次写好即不变的文档），且**已挪出 `references/`**——
> 该目录语义为「agent 只读」，在其中要求写入是 phase 10 长期零条目的机制原因。完整说明见 `references/learnings-loop.md`。
> 只记"检索方法学"经验（怎么找更准），**绝不**记用户隐私原文；涉及个人敏感内容仅记抽象方法。

---

> 首次运行时由 Skill 追加第一条；此处保留模板表头。每条格式（七字段）：

```
### [YYYY-MM-DD] <本次任务主题短码>
- 触发 Query：<用户原话>
- 歧义/坑点：<本次最易漏召或误判的点>
- 消解方式：<如何界定/映射才命中>
- 可复用映射：<新增的 口语→规范 或 实体别名>
- 结果质量：<命中/漏召/误判，及改进>
- 下次建议：<一句话给下次先验>
- 校验：<跑 check_learnings.py 的结果>
```

<!-- 条目区：由 phase 10 append，勿手工重排；每 30 条回看去重一次 -->

### [2026-10-01] deep-research 改名改造·验收检索
- 触发 Query：查一下这次 deep-research 改名与结构手术改造，到底有哪些产出文档、重点分别是什么
- 歧义/坑点：旧名 `deep-search` 与新名 `deep-research` 并存期，按「deep research」全词搜会**漏掉全部历史产物**（历史产物 tag 仍是 `deep-search-report`）；只搜新名也会漏掉 CHANGELOG 里的沿革条目。另外 `references/` 目录语义是只读，把"经验沉淀"当检索目标搜进去，等于在数据文件里找答案
- 消解方式：检索阶段**双认双搜**（新名 + 旧名各一遍再并集），判读阶段再区分「当前品牌」与「历史兼容」；数据文件（learnings）与说明文档（learnings-loop）分开定位——要规则读 references，要条目读 state
- 可复用映射：「改名残留」→ 同时 grep `deep-search|deep_research|深度搜索` 三写法的并集；「学习闭环」→ `state/learnings.md`（数据）≠ `references/learnings-loop.md`（规则）
- 结果质量：命中——双认检索把 CHANGELOG 沿革、SKILL.md 兼容注记、delivery 双 tag 约定一次找齐；教训是**先定目录语义再检索**（只读目录 vs 运行态目录），否则会往错目录里找数据
- 下次建议：遇到"某 skill 改过名/搬过家"的检索任务，开局就把旧名三写法列入必搜词表，别等漏召了再补
- 校验：跑 `check_learnings.py --json` → `1 条：ERROR 0 / WARN 0`，退出码 0
