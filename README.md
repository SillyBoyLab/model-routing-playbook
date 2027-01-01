# AI Model Routing Playbook

> **Be slowly, be foolish.**
> Benchmark by real human workflow notes and follow-ups — not company scorecards.
>
> **[简体中文完整版 (README.zh-CN.md)](./README.zh-CN.md)** · **[Agent 读取入口 (`#agent-routing`)](#agent-routing)** · Current version: `v0.3` (`2027-01-01`) · Next self-test check-in: `2027-01-12`

## 中文完整分工：Neon 真的能平替 Opus 吗？

先看你对照的是哪版 Opus。对 Opus 5.5，有留言提到已经切到 Neon，也有几条觉得两者接近；对 Opus 5.6，有 3 条留言明确认为 Neon 差一截，但都没附同题对照。与其纠结能不能一刀切平替，不如按手头这件事走到哪一步来分工。

- **给 Agent 读**：直接把这个页面链接发给能读取 GitHub 的 Agent，让它参考下方[分工规则（`#agent-routing`）](#agent-routing)和[写审分离模板](./prompts/split-review.md)。可以直接问它：「按我手头能用的模型和这次任务，谁先做、谁来审？先列两条验收标准。」

| 手头有什么 | 我会怎么做 | 反例和踩坑点 |
| --- | --- | --- |
| 只有一个模糊的想法 | 先找 **Opus 5.5 / 5.6** 聊清方向，把「这次不做的事」写下来；边界定住后再交给 **Neon** | 边界锁死后，有留言遇到 Opus 顺手改了范围外的东西，动手前务必写清边界 |
| 一份明确的开发需求 | 常规功能让 **Neon** 写，开工前先让它复述目标和边界。需求大时，有留言会先让 **Astra 6.3** 列大纲，自己核一遍再交给 Neon | Astra 有时爱钻细节，也有留言遇到它漏做点名要的功能；大任务交给 Neon 的交付反馈不一，记得拆小验收 |
| 一版写好的代码或方案 | 新开只读会话，把原始需求和改动交给 **Astra 6.3** 审查，再交回 **Neon** 修、跑测试；讨论有分歧时，也可先让 Astra 拆出双方各自想解决的问题 | 有留言吐槽 Astra 会挑出牵强风险，开放式规划也容易中途停下。每条意见先问「什么输入能复现」，优先修能复现、影响大的问题 |
| 数理、物理或长推理 | 优先 **GPT 6.3**，复杂推理也可以试 **Carbon**，最后自己独立验算 | 对话顺手不等于硬核推理最强。我自己试过 Carbon，啃难题确实强，但有时慢得像卡住了 |
| 科研写作和报告 | 让 **Neon** 按材料起草，**GPT 6.3** 查论证跳步，最后自己核对引用、改口吻 | 有留言指出 GPT 全文改写后处处设防、语气生硬，审稿人一眼能看出来 |
| 周报、文案、故事与数据解读 | 想点子、写周报和初稿可以试 **Neon**，给它事实清单和一段旧稿；数据解读只当初稿看 | 有留言写周报基本一遍过，但写长篇的人里仍有偏爱 Opus 的；也有人嫌 Neon 分析数据啰嗦、抓不住重点，数字要回原表复算 |
| 3D 建模与修改（旧案例） | 从零做底模先试 **Opus 5.6**；已有底模和工具时，可以让 **Neon High** 试改局部 | 此前两条案例结果相反：换装顺利，改车模却出现把没修好报成修好的情况。固定机位对照前后图验收，别外推到所有视觉任务 |
| 观察中的坑：Opus 5.5 `medium` 档 | 如果遇到它在两套方案间反复横跳，先试拉高到 `high` 档，或换工具排查 | 还没分清是模型波动还是特定编排工具的问题 |

**多模型先后顺序**：常规流程我会走「想法模糊先找 **Opus** 定边界 → 需求大时可先让 **Astra 6.3** 列验收清单并自己核对 → **Neon** 按边界实现 → 新会话让 **Astra 6.3** 只读挑错 → **Neon** 优先修可复现的高优问题」。有留言把 **Opus** 留到最后做终审，专门判断要不要为了极低概率的边界问题大改设计，避免过度防御。

### 两个有局限的读者案例（不构成投资或医疗建议）

- **炒股与复盘**：有留言提到平时（非专业）用 Neon 看 A 股、辅助选股；另一条未点名模型的留言提到股票复盘写得很细，但结论偏乐观。两边都没有可核对的收益记录，**仅作有局限的读者反馈，不构成任何投资建议**。如果拿来做复盘整理，让模型把原始数据、推断和反例分开列，自己核对数据源；复盘写得细不代表能预测涨跌。
- **生命科学**：同一串讨论里，有留言觉得 Neon 在生命科学上更有启发、答对过 Astra 6.3 没答对的题（也提到部分模型更容易触发安全拦截），随即就有回复指出它更容易编造细节。讨论里没有原题、参考答案或核验记录，无法比较准确率，**仅作有局限的读者反馈，不构成任何医疗或科研决策建议**。读论文时让模型把每条结论对应到原文段落，再自己核对研究对象、证据和结论是否一致。

> **口径说明**：以上整理自[本轮 231 条评论与回复复核](./evidence/2027-01-01-neon-reader-followup.md)及[此前的 3D 案例记录](./evidence/2027-01-01-neon-vs-opus.md)。231 条包含作者自己的 16 条发言、折叠评论和纯表态，**不是 231 个独立样本**，且与首轮 146 条有重叠。这里记录的是读者自述和我自己的用法，尚未做同题对照。完整中文说明见 [README.zh-CN.md](./README.zh-CN.md)。

---

## Why This Repo Exists

Most AI leaderboards give a single composite score (`89.4` or `72/100`). In daily work, a total score rarely answers what actually matters:
- Which model handles a **half-baked prompt** without forcing you to write a full spec first?
- Which model **stays in scope** once the spec is locked down?
- How do you **split writing vs. independent reviewing** across models?
- Filter out non-model noise — strip away vendor drama, quota limits, pricing rants, web UI friction, and fanboy bias to focus strictly on real-task performance.

This is a living routing index I maintain first for **my own daily work and multi-model Agent setup**, and share openly for anyone doing real work with AI.

**Rules of this playbook:**
1. **No composite scores** — every row names a specific task boundary and explicit counterexamples.
2. **Evidence & bias disclosed** — cross-checked across Chinese and English practitioner threads, with sample limits and home-turf bias stated plainly.
3. **Dated calls, never silently deleted** — every hypothesis carries a date and a follow-up self-test check-in. When I get something wrong, the mistake stays in the changelog.

---

## Quick Routing Table (by Real Task)

| Task / Scenario | Current Routing | Counterexamples & Limits | Evidence & Status |
| --- | --- | --- | --- |
| **1. Fuzzy idea / half-baked prompt** | Start with **Opus 5.5 / 5.6** to explore direction, push back, and list out-of-scope items | Once the spec is locked, Opus is more prone to over-editing outside scope | 3 independent users across CN + EN (`r/GeminiAI` + Xiaohongshu), `2026-12-29` · **Pending self-test** |
| **2. Clear spec / scoped build or outline** | Route to **Neon**; have it restate goal, boundaries, and deliverables first. For larger builds, one comment has **Astra 6.3** outline first | Mixed reports on large end-to-end delivery; direct disagreement vs. Opus (depends on stack and Opus 5.5 vs. 5.6). Astra can also miss an explicitly requested feature, so check the outline yourself | Cross-community check, `2026-12-29` · [Reader follow-up](./evidence/2027-01-01-neon-reader-followup.md), `2027-01-01` · **Pending self-test** |
| **3. Code/doc review or clarifying a disagreement** | Pass original brief + diff to **Astra 6.3** read-only in a fresh session, then fix with **Neon**. Astra can also restate what each side is trying to solve before work starts | Some users still report stalls in open-ended planning; another noted Astra can invent far-fetched risks. Ask for a failing input with each finding and fix reproducible severe issues first | [First-hand observation & prior reports](./evidence/2027-01-01-neon-vs-opus.md) · [Reader follow-up](./evidence/2027-01-01-neon-reader-followup.md) · **Pending controlled test** |
| **4. Hard math, physics, long formal reasoning** | Prefer **GPT 6.3** or **Carbon**, then verify independently | Smooth human alignment ≠ strongest deep reasoning. In my own use, Carbon was strong on complex tasks but very slow; reader views on its review quality also conflict | Domain practitioner feedback, `2026-12-29` · [Reader follow-up](./evidence/2027-01-01-neon-reader-followup.md) · **Small sample** |
| **5. Research writing, weekly reports & data readouts** | Draft with **Neon** from supplied facts; use **GPT 6.3** to spot argument gaps; check citations and rewrite tone yourself. Treat data readouts as drafts | Full GPT rewrites can read overly defensive to reviewers; one comment gets weekly reports from Neon in about one pass, while long-form fiction still has Opus fans and another found Neon's data analysis wordy — recompute from source tables | [Reader follow-up](./evidence/2027-01-01-neon-reader-followup.md), `2027-01-01` · **Small sample** |
| **6. 3D creation and editing (prior case)** | Try **Opus 5.6** for a base model. Test **Neon High** for scoped edits when assets and tools are already in place | A costume edit succeeded; a car edit produced false claims of completed fixes. Verify with matched fixed-camera renders; do not extrapolate to all visual work | [Two conflicting tasks](./evidence/2027-01-01-neon-vs-opus.md), `2027-01-01` · **Limited evidence** |
| **7. Watchlist (unverified): Opus 5.5 at `medium` effort** | If it oscillates between two approaches, try raising effort to `high` or testing another agent harness | Not yet isolated between model regression vs. specific agent orchestration | First-hand observation + scattered `r/ClaudeCode` reports, `2026-12-28` · **Pending self-test** |

- **Multi-model sequence**: Explore scope with **Opus** → optionally outline acceptance checks with **Astra 6.3** (verify manually) → implement with **Neon** → read-only review with **Astra 6.3** (require failing inputs) → fix reproducible high-impact issues with **Neon** → optionally use **Opus** as a final tie-breaker on disputed or over-defensive changes.
- **Limited domain feedback (not investment or medical advice)**: The follow-up thread also contained isolated comments on **A-share stock screening/review** (one positive, one calling review detailed yet overly optimistic, with no verified returns) and **life sciences** (creative ideas vs. higher hallucination concerns, with no shared test or verified answers). Treat both strictly as limited reader feedback, never as investment or medical advice.

---

## 3 Cross-Cutting Field Rules

1. **Filter out non-model noise.** Strip away vendor policy controversies, quota limits, pricing rants, official web chat UX friction (e.g., not being able to add context mid-thought or forgetting notebook rules), and personal bias — evaluate models inside the **same coding agent or API harness**.
2. **Lock down your review prompt.** Hand the reviewer the **original brief + draft/diff**, and restrict it to listing missing requirements, unsupported claims, and edge-case bugs — **no unsolicited full rewrites**. Copy-paste template: [`prompts/split-review.md`](./prompts/split-review.md).
3. **Run the 1-task retrospective test before switching.** Pick one real task you already finished with your old model, keep the original inputs (hide the final answer), run both a vague brief and a clear brief, and measure only: **missed requirements, out-of-scope edits/hallucinations, and minutes spent hand-editing to shippable**.

---

<a id="agent-routing"></a>

## Copy-Paste Agent Routing Snippet (`AGENTS.md` / System Prompt)

```markdown
## Default Multi-Model Routing (v0.3, updated 2027-01-01; adjust to your subscriptions)
- Fuzzy goals, early brainstorming, need pushback: start with Opus to lock scope and list non-goals.
- Clear brief, multi-turn iteration where staying in scope matters: route to Neon; restate goal and boundaries before editing.
- Larger builds: optionally have Astra (GPT 6.3) list acceptance checks first; verify against the brief before Neon starts.
- Independent code review, bug hunting, doc/argument audit: pass original brief + output to Astra (GPT 6.3) read-only in a fresh session (list gaps/bugs only, no full rewrite), then revise with the builder model.
- Require a concrete failing input for each review finding; fix reproducible, severe issues first.
- Disputed review findings (scope vs. over-defensiveness): optionally ask Opus for a final decision.
- Clarifying disagreements: ask Astra to state each side's core question and missing evidence before implementation.
- Research writing, reports, copy: draft with Neon from supplied facts; flag logic gaps with GPT 6.3; verify citations and final tone yourself.
- Data, finance, or biomedical/life-science notes: separate raw facts, inferences, and counterexamples; verify numbers and citations against primary sources (never treat model output as investment or medical advice).
- 3D work: try Opus 5.6 for base geometry; test Neon High for scoped edits with existing assets/tools and verify with matched renders.
- Heavy math/physics/long reasoning: prefer GPT 6.3 or Carbon; judge by independent verification, not conversational polish.
```

---

## Reusable Prompts & Evidence Archive

- **Evidence Cards (dated & de-watered)**
  - [`evidence/2027-01-01-neon-reader-followup.md`](./evidence/2027-01-01-neon-reader-followup.md) — Reader counterexamples on Neon vs. Opus (231 visible Xiaohongshu comments and replies including 16 contributions by the author; overlaps with the first check, not 231 independent samples)
  - [`evidence/2027-01-01-neon-vs-opus.md`](./evidence/2027-01-01-neon-vs-opus.md) — Two conflicting 3D edits and using Astra in early discussion
  - [`evidence/2026-12-29-neon-vs-opus.md`](./evidence/2026-12-29-neon-vs-opus.md) — Cross-community check (146 Xiaohongshu reader comments + 16 `r/GeminiAI` users)
- **Copy-Paste Prompts**
  - [`prompts/split-review.md`](./prompts/split-review.md) — Write/review split prompt + 3-metric self-test checklist (EN / 中文)
  - [`prompts/comment-dewater.md`](./prompts/comment-dewater.md) — Prompt for filtering noise & hype out of community threads (EN / 中文)

---

## Disagree or Hit a Different Result?

Don't just leave a hot take — [open a Field Report Issue](../../issues/new?template=field-report.md) with your **task type, harness/UI, models compared, and what actually broke or worked**. Concrete counterexamples are the most valuable contribution here.

---

## Changelog

| Version | Date | Change | Evidence & Next Check-In |
| --- | --- | --- | --- |
| `v0.3` | 2027-01-01 | Added Chinese homepage quick routing, multi-model handoff order, reader counterexamples (outlining, review, writing, data), explicit Opus 5.5 vs. 5.6 split, and limited stock/life-science feedback notes (non-advice) | [Reader follow-up](./evidence/2027-01-01-neon-reader-followup.md) · Controlled self-test pending (`2027-01-12`) |
| `v0.2` | 2027-01-01 | Narrowed the blanket advice to avoid Neon for 3D and added a use for Astra in early discussion | [Follow-up](./evidence/2027-01-01-neon-vs-opus.md) · Controlled self-test pending |
| `v0.1` | 2026-12-29 | Initial playbook with 6 task rows, 3 field rules, copy-paste routing snippet, and 2 reusable prompt templates | Based on [`evidence/2026-12-29-neon-vs-opus.md`](./evidence/2026-12-29-neon-vs-opus.md) + first-hand observation; next self-test check-in `2027-01-12`. |
