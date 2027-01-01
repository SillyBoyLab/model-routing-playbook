# AI Model Routing Playbook

> **Be slowly, be foolish.**
> Benchmark by human real comments and real workflow follow-ups — not company scorecards.
>
> **[简体中文版 (README.zh-CN.md)](./README.zh-CN.md)** · Current version: `v0.2` (2027-01-01) · Next self-test check-in: `2027-01-12`
>
> **[Can Gemini Neon take over from Opus?](./evidence/2027-01-01-neon-vs-opus.md)** Two conflicting 3D edits and a new use for Astra before implementation. Chinese notes with an English summary.

## Why this repo exists

Most AI leaderboards give a single composite score (`89.4` or `72/100`). In real daily work, a total score rarely answers what actually matters:
- Which model handles a **half-baked prompt** without forcing you to write a full spec first?
- Which model **stays in scope** once the spec is locked down?
- How do you **split writing vs. independent reviewing** across models?
- Filter out extraneous noise—strip away vendor antics/policy drama, quota limits, pricing rants, web UI friction, and personal bias to focus strictly on real-task model performance.

This is a living routing index I maintain first for **my own daily work and multi-model Agent setup**, and share openly for anyone doing real work with AI.

**Rules of this playbook:**
1. **No composite scores** — every row names a specific task boundary and explicit counterexamples.
2. **Evidence & bias disclosed** — cross-checked across English and Chinese practitioner communities, with sample limits and home-turf bias stated plainly.
3. **Dated calls, never silently deleted** — every hypothesis carries a date and a follow-up self-test check-in. When I get something wrong, the mistake stays in the changelog.

---

## Quick Routing Table (by Real Task)

| Task / Scenario | Current Routing | Counterexamples & Limits | Evidence & Status |
| --- | --- | --- | --- |
| **1. Fuzzy idea / half-baked prompt** | Start with **Opus 5.5 / 5.6** to explore direction and push back when needed | Once the spec is locked, Opus is more prone to over-editing outside scope | 3 independent users across CN + EN (`r/GeminiAI` + Xiaohongshu), `2026-12-29` · **Pending self-test** |
| **2. Clear spec / scoped feature or draft** | Route to **Neon**; have it restate goal, boundaries, and deliverables first | Mixed reports on large end-to-end delivery; direct disagreement on pure coding vs. Opus (depends heavily on stack & Opus 5.5 vs. 5.6) | Cross-community check, `2026-12-29` · **Pending self-test** |
| **3. Review or clarify a disagreement** | Ask Astra 6.3 to review a draft against its brief, or state the question each person is trying to answer before work starts | Some users still report stalls in open-ended planning | [First-hand observation and prior reports](./evidence/2027-01-01-neon-vs-opus.md) · Pending controlled test |
| **4. 3D creation and editing** | Try Opus 5.6 for a base model. Test Neon High for edits with assets and tools in place | A costume edit worked. A car edit produced false claims of success. Verify with matched renders | [Two different tasks](./evidence/2027-01-01-neon-vs-opus.md) · Limited evidence for other visual work |
| **5. Hard math, physics, long formal reasoning** | Prefer **GPT 6.3** or **Carbon** | Smooth human alignment ≠ strongest deep reasoning; do not extrapolate from everyday coding feel | Domain-specific practitioner feedback, `2026-12-29` · **Small sample** |
| **6. Watchlist (unverified): Opus 5.5 at `medium` effort** | If it oscillates between two approaches, try raising effort to `high` or testing another agent harness | Not yet isolated between model regression vs. specific agent orchestration | First-hand observation + scattered `r/ClaudeCode` reports, `2026-12-28` · **Pending self-test** |

---

## 3 Cross-Cutting Field Rules

1. **Filter out non-model noise.** Strip away vendor antics/policy controversies, quota limits, pricing rants, official web chat UX friction (e.g., not being able to add context mid-thought or notebook rule-forgetting), and personal fanboy bias—focus strictly on real-task model performance inside the **same coding agent or API harness**.
2. **Lock down your review prompt.** Hand the reviewer the **original brief + draft/diff**, and restrict it to listing missing requirements, unsupported claims, and edge-case bugs — **no unsolicited full rewrites**. Copy-paste template: [`prompts/split-review.md`](./prompts/split-review.md).
3. **Run the 1-task retrospective test before switching.** Pick a real task you already finished with your old model, keep the original inputs (hide the final answer), run both a vague brief and a clear brief, and measure only: **missed requirements, out-of-scope edits/hallucinations, and minutes spent hand-editing to shippable**.

---

## Copy-Paste Agent Routing Snippet (`AGENTS.md` / System Prompt)

```markdown
## Default Multi-Model Routing (updated 2027-01-01; adjust to your subscriptions)
- Fuzzy goals, early brainstorming, need pushback: start with Opus to lock scope.
- Clear brief, multi-turn iteration where staying in scope matters: route to Neon; confirm boundaries before editing.
- Independent code review, bug hunting, argument/doc audit: pass original brief + output to Astra (GPT 6.3) read-only (list gaps/bugs only, no rewrite), then revise with the builder model.
- To clarify a disagreement, ask Astra to state each side’s question and what evidence is missing.
- Try Opus 5.6 for base geometry. Test Neon High for edits with existing tools and check matched renders.
- Heavy math/physics/long reasoning: prefer GPT 6.3 or Carbon; judge by verified results, not conversational polish.
```

---

## Reusable Prompts & Evidence Archive

- **Evidence Cards (dated & de-watered)**
  - [`evidence/2026-12-29-neon-vs-opus.md`](./evidence/2026-12-29-neon-vs-opus.md) — Cross-community check (146 Xiaohongshu replies + 16 `r/GeminiAI` users)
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
| `v0.2` | 2027-01-01 | Narrowed the blanket advice to avoid Neon for 3D and added a use for Astra in early discussion | [Follow-up](./evidence/2027-01-01-neon-vs-opus.md) · Controlled self-test pending |
| `v0.1` | 2026-12-29 | Initial playbook with 6 task rows, 3 field rules, copy-paste routing snippet, and 2 reusable prompt templates | Based on [`evidence/2026-12-29-neon-vs-opus.md`](./evidence/2026-12-29-neon-vs-opus.md) + first-hand observation; next self-test check-in `2027-01-12`. |
