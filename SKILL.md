---
name: enterprise-ai-assistant
description: >-
  Enterprise-grade AI assistant architect & generator (企业Ai助理). Given a
  company's multi-folder local or Feishu knowledge base (strategy, product,
  marketing, sales/CRM, delivery/support, supply chain, finance/tax, legal,
  HR/admin, shared company assets, and messy archives), performs read-only
  per-directory auditing, triages and classifies mixed folders, plans a
  custom-tailored "1 Super Coordinator + N Specialist Sub-Assistants" linked
  architecture (or single assistant when simple) with strict 3-tier privacy
  isolation, and delivers FDE client-ready artifacts (boss-friendly HTML
  dashboard, interactive HTML delivery workbench, pre-delivery verifier, and
  Mac mini/Feishu digest kit). Use when a user asks to turn a company or
  multi-department knowledge base into an enterprise AI assistant system
  (当用户提供企业知识库、多部门资料夹或要求搭建“企业Ai助理 / 超级总控+多AI助理联动 / FDE企业交付AI助理”时使用).
---

# 企业 Ai 助理（Enterprise AI Assistant Architect）

把任意形态、多部门混杂的企业知识库，先做**只读体检与目录分类整理策划**，再量身构建可长期维护、跨工具接力（Cursor / Claude Code / Codex）且支持 **「1 超级总控 + N 专职子助理联动」** 的企业级 AI 助理体系。

## 核心铁律（Enterprise Principles）

1. **绝不逼企业多选一，也绝不机械 1:1 按目录建助理**：企业知识库往往横跨财务、产品、营销、销售、交付、供应链、法务、人事等多个领域，还夹杂未整理的杂货间。禁止让用户在多个业务域里“只能选一个”；同样禁止不加分析按文件夹个数硬建助理。必须先对每个目录做**分类整理与去向策划**（单设专职子助理 / 合并归入同一子助理 / 共享只读底料 / 混杂先分类整理或跳过）。
2. **先只读体检、再抽样，不破坏企业原件**：本地库先跑 `scripts/audit_kb.py`，飞书云端库先跑 `scripts/audit_feishu_wiki.py`；原件只读不改、不私自搬空。混杂目录默认先建逻辑归类映射，仅在本人批准迁移单后再物理整理。
3. **三层权限与数据隔离**：明确区分 **L1 共享只读层**（公司简介/通用制度）、**L2 部门专职层**（产品/营销/销售/交付/供应链）、**L3 高敏受限层**（财务原始流水、薪酬绩效简历、未脱敏合同、老板私密笔记）。跨助理联动只能通过 `共享总线/` 传递脱敏后的**结论卡**，原始财务/薪酬明细绝不外泄。
4. **人事目录必须拆两半**：识别到人力/行政资料时，主动把「员工手册/通用制度」划入 L1 共享只读，把「简历/薪酬/绩效」划入 L3 高敏受限。
5. **算账走脚本，模型不心算**：财务流水、成本毛利、库存采购、订单统计一律由本地确定性 Python 脚本计算；高严谨合同/合规条款必须附原件位置、缺据拒答。
6. **多客户适配交付（FDE 交付标准）**：不把单一工具或硬件写死成所有企业的默认答案。始终分开写清「维护源头 / 运行环境 / 客户交付入口」；非技术老板/业务团队交付全程零命令行、首发必带看板（`看板.html`）或定时汇报及一页纸交接培训；技术团队保留三端工作区与维护附录。
7. **硬门禁与交付前强制校验**：Stage 3 方案未获明确确认前，不创建任何目标工作区文件；Stage 5 交付前必须运行 `scripts/verify_workspace.py` 清零断链与明文密钥风险。

## 5 阶段企业构建流程

```text
Task Progress:
- [ ] Stage 1: 企业全景只读体检（本地目录画像 + 飞书云端目录树）
- [ ] Stage 2: 分类整理、权限分级与联动需求访谈
- [ ] Stage 3: 《企业助理编排与交付方案》硬门禁 [HARD GATE]
- [ ] Stage 4: 按需生成超级总控、专职子助理、联动总线与交付套件
- [ ] Stage 5: 交付前一键校验 + 跨部门联动实测 + 客户交接培训
```

---

### Stage 1: 企业全景只读体检（Read-Only）

1. 运行内置体检脚本（不写任何文件）：
```bash
# 本地企业知识库（逐目录画像、识别 10+1 企业领域信号与混杂目录）
python scripts/audit_kb.py "<kb_path>" --format markdown

# 企业资料主要在飞书知识库时（先列空间请本人选定，再单空间只读扫描）
python scripts/audit_feishu_wiki.py --profile <profile> --list-spaces
python scripts/audit_feishu_wiki.py --profile <profile> --space-id <space_id> --format markdown
```
2. 抽样阅读 **5–12 份高信号文件**（每个关键业务目录至少抽 1–2 份），结合 [references/enterprise-taxonomy.md](references/enterprise-taxonomy.md) 识别 10 大企业业务区 + 1 个杂货间、6 种数据形态、4 类通用需求及已有旧 AI 配置/规则/Obsidian 库（绝不读取 `mcp.json` 内容）。
3. 输出简洁的 **《企业知识库体检画像》**：按目录列出构成、命中的业务领域、权限敏感度初判、混杂待整理目录、已有 AI 资产与主要风险。

---

### Stage 2: 分类整理、权限分级与联动对齐访谈

只问文件看不出来的事，每轮 **3–5 题**：
1. **目录分类与整理确认**：展示初步《目录去向表》（哪些单设专职子助理、哪些合并、哪些作为 L1 共享底料、哪些混杂目录先做逻辑映射还是物理整理、哪些历史目录跳过），请负责人增删改名。
2. **拓扑与核心跨部门联动场景**：确认是否采用 **「1 超级总控 + N 专职子助理（建议 2–5 个）」**，并锁定最想先跑通的 **1–2 个跨部门联动场景**（参考 [references/enterprise-taxonomy.md](references/enterprise-taxonomy.md) 5 大剧本）以及 **1–3 个单域高频任务**。
3. **三层权限与人机红线**：确认谁能看财务/薪酬/老板私密层；若有人事资料，确认拆分「通用制度 vs 薪酬简历」；确认哪些对外动作（报价、发客户消息、发布、付款、删改原件）必须人工拍板。
4. **使用人群与交付形态（多客户适配）**：确认核心使用人技术门槛（不懂编程的老板与业务团队 / 业务+IT 协同 / 研发团队）、常用协作入口（飞书 / 微信企微 / 钉钉 / 本地 IDE）、运行部署环境（Mac mini + Codex / 企业内网主机 / 云主机）以及日常可见触达（网页看板 `看板.html` / 飞书或微信定时汇报 / 到期提醒）。
5. **活源头与旧配置去留**：若涉及持续更新的飞书/微信/报表或已有旧 AI 规则，确认增量频率与新旧冲突裁决规则。

未拍板项记入 `全局/待确认.md`，绝不替客户编造目标、报价、周期或权限范围。

---

### Stage 3: 《企业助理编排与交付方案》`[HARD GATE]`

阅读 [architecture-patterns.md](architecture-patterns.md) 与 [references/enterprise-taxonomy.md](references/enterprise-taxonomy.md)，输出完整方案：
1. **企业目录分类与归属策划表**：逐目录写明去向（专职子助理 / 合并 / L1 共享只读 / 分类整理或跳过）与权限等级（L1/L2/L3）。
2. **总控与多子助理编排图**：选定单体助理或「1 超级总控 + N 专职子助理（2–5 个）」，写清各子助理职责、数据隔离边界与 `共享总线/` 结论卡流转顺序。
3. **跨部门联动剧本与冲突裁决**：写出 1–2 套高频联动剧本（如：产品核卖点 → 财务算底价 → 营销出文案 → 总控终审），明确冲突优先级（如财务/法务底线 > 产品事实 > 营销创意）。
4. **目录骨架、脚本与防爆策略**：拟建清单、数值/聊天脚本分工、转写/提醒/增量模块。
5. **交付形态与升级路线**：明确「维护源头 / 运行环境 / 客户交付入口」三分离；面向非技术老板默认在首期包含老板网页看板或定时汇报 + 上线验收单 + 一页纸操作卡。

**HARD GATE**：停下等本人明确批准或修改；确认前不创建或修改任何目标项目文件。

---

### Stage 4: 按需生成企业级 AI 助理体系

按 [templates.md](templates.md) 索引只加载本次需要的子模板（切勿一次性全量硬塞）：
- 核心底座：[references/templates-core.md](references/templates-core.md)
- 多助理总控与交接总线：[references/templates-multi-agent.md](references/templates-multi-agent.md)
- 专项数据形态与定时/看板：[references/templates-modalities.md](references/templates-modalities.md)
- 外部客户 FDE 交付与 Mac mini/飞书套件：[references/templates-client-delivery.md](references/templates-client-delivery.md)

生成经批准的全部组件：
1. 根目录超级总控 `AGENTS.md`（<= 150 行）、`CLAUDE.md`、`README.md`、`使用指南.md`；
2. `全局/关于我.md`、`全局/待确认.md`、`资料索引/目录分类与归属策划表.md`、`规范/上下文使用规则.md`、`规范/工作标准/`；
3. 各批准的专职子助理目录 `助理/<专职名>/AGENTS.md`（<= 100 行，含独立脚本与红线）及 `共享总线/交接单模板.md`；
4. 按需复制 `scripts/check_reminders.py`、`scripts/build_dashboard.py`（支持 `--format both` 生成 `看板.md` 与老板可读 `看板.html`）、`scripts/push_feishu_digest.py`、`assets/com.fde.ai-assistant.daily.plist.tpl`；
5. 面向外部客户交付时，生成适配版 `上线验收单.md`、`交接培训一页纸操作卡.md`，并可复制 `assets/fde-delivery-workbench.html` 作为现场交互演示与验收工作台。

---

### Stage 5: 交付前校验、联动实测与交接培训

1. **先跑确定性体检脚本**（有 FAIL 必须先修完）：
```bash
python scripts/verify_workspace.py "<workspace_path>" --format markdown
```
2. **跨部门联动实战验证**：通过根目录超级总控 `AGENTS.md` 跑通 1 次真实小任务（如单域任务 + 1 次跨两助理通过 `共享总线/` 结论卡的串联任务），确认财务/高敏原件未被越权读取，并完成 1 次写回与新会话冷启动复测。
3. **按需检查脚本与活源头**：提醒检查、网页看板生成（`build_dashboard.py --format both`）、动态信息源近 3 天抽样核对、飞书推送 `--dry-run`。
4. **客户交接培训**：带客户用零术语走通 3 个日常动作（派活 / 看看板或汇报 / 口头纠偏）、4 条红线与 3 步异常自检，明确区分「本地已保存 / 已同步客户侧 / 客户已验收」。

## 内置资源地图

- 企业 10+1 业务分类、三层权限与 5 大跨部门联动剧本：[references/enterprise-taxonomy.md](references/enterprise-taxonomy.md)
- 拓扑选型、数据形态与 15 条反模式：[architecture-patterns.md](architecture-patterns.md)
- 按需模板总索引：[templates.md](templates.md)
- 企业本地知识库只读体检（10+1 领域与混杂度检测）：`scripts/audit_kb.py`
- 飞书云端知识库只读体检：`scripts/audit_feishu_wiki.py`
- 交付前一键体检（含子助理规范、断链与密钥防泄漏）：`scripts/verify_workspace.py`
- 老板可读网页看板 & Markdown 看板生成：`scripts/build_dashboard.py`
- 提醒台账检查：`scripts/check_reminders.py`
- 内部飞书定时汇报同步与 Mac mini `launchd` 模板：`scripts/push_feishu_digest.py`、`assets/com.fde.ai-assistant.daily.plist.tpl`
- 交互网页版 FDE 客户交付工作台：`assets/fde-delivery-workbench.html`
- 自动化回归自测：`scripts/test_skill.py`
