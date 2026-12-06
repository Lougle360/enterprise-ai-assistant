# 企业 Ai 助理 (`enterprise-ai-assistant`)

把一个多部门、多形态、甚至还混杂着历史旧文件的**企业知识库**（本地目录或飞书知识库），先做只读体检与目录分类策划，再量身搭建 **「1 超级总控 + N 专职子助理联动」** 的企业级 AI 助理体系，并配齐 FDE 客户交付全套工具（老板网页看板、交互交付工作台、交付前一键体检、Mac mini + 飞书定时套件）。

## 为什么单独做「企业 Ai 助理」？

- **不做“多选一”单选题**：企业库里同时有财务、产品、营销、销售、交付、供应链、法务、人事，不能逼老板只能选一个。
- **不机械 1:1 按目录建助理**：先分析所有目录，把混杂目录标出来先分类整理，把相关目录合并，把公司简介/通用制度设为共享只读底料，把人事目录拆成「通用制度 vs 薪酬简历」，再只给真正独立的业务域建 2–5 个专职子助理。
- **三层权限隔离 + 跨部门联动**：财务原始流水、薪酬绩效锁死在高敏区，只通过 `共享总线/` 输出脱敏「结论卡」供下游助理使用；由根目录「超级总控」统一拆单串联与终审红线。
- **适配不同客户形态**：不写死单一硬件或协作工具；面向不懂编程的老板自带网页看板和一页纸零术语操作卡，面向技术团队保留三端接力（Cursor / Codex / Claude Code）。

## 内置企业 10+1 知识分类与 5 大联动剧本

详见 [references/enterprise-taxonomy.md](references/enterprise-taxonomy.md)：
- **10 大企业业务区 + 1 杂货间**：战略经营、产品研发、市场营销、销售商务、项目交付与客服、供应链采购库存、财务税务成本、法务合同证照、人力行政培训（强制拆半）、企业公共底座（共享只读不单设助理）、杂货间与历史沉淀（先分类整理/归档跳过）。
- **5 大高频跨部门联动**：促销/新品上线、大客户定制报价、重大客诉闭环、老板周/月经营复盘、新人入职/客户交接包拼装。

## 常用命令与自测

```bash
# 1. 企业本地知识库只读体检（按目录识别 10+1 领域与混杂度）
python scripts/audit_kb.py "<企业知识库路径>" --format markdown

# 2. 飞书云端知识库只读体检
python scripts/audit_feishu_wiki.py --profile personal --list-spaces
python scripts/audit_feishu_wiki.py --profile personal --space-id <space_id>

# 3. 生成老板可直接点开的网页版看板 + Markdown 看板
python scripts/build_dashboard.py --root "<工作区路径>" --format both

# 4. 交付前一键体检（含子助理 AGENTS.md、断链、明文密钥防泄漏）
python scripts/verify_workspace.py "<工作区路径>"

# 5. 运行本 Skill 全套自动化回归测试
python scripts/test_skill.py
```

## 安装到 Cursor / Claude Code / Codex

将本仓库克隆到本地，并复制到（或软链接到）对应工具的 `skills/enterprise-ai-assistant` 目录：

```bash
git clone https://github.com/Lougle360/enterprise-ai-assistant.git ~/.cursor/skills/enterprise-ai-assistant
```

## 怎么触发

在 Cursor / Codex / Claude Code 中直接说：

> 用企业Ai助理研究一下 `<企业知识库路径>`，帮我做目录分类整理策划，并设计一套超级总控联动方案。

---

*本文在 AI 辅助下完成，内容和观点由本人审定*
