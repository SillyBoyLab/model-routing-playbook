# Evidence #01 · Can Neon Replace Opus 5.5 / 5.6? (2026-12-29)

> **Status**: Community cross-check complete · **Scheduled self-test check-in**: `2027-01-12`
> **Verdict (as of 2026-12-29)**: Not enough side-by-side evidence to replace Opus across a full workflow, but two clear cross-community boundaries and one strong multi-model workflow pattern emerged.

---

## 1. Sample & Filtering Method (样本与去水口径)

- **Chinese sample (Xiaohongshu, 2026-12-28)**: 161 raw rows → excluded 8 UI/misaligned rows and 7 author comments → **146 reader comments** reviewed.
- **English sample (Reddit `r/GeminiAI`, up to 2026-12-29)**: 19 total comments → excluded 2 OP comments → **17 reader comments from 16 distinct users** (8 provided concrete tasks, workflows, or client/harness conditions).
- **Filtering rules**:
  - Merged multiple consecutive comments by the same person into one experience.
  - Excluded pure hype/hate (`Yes`, `much better`, memes/GIFs), tool promotions, and quota/pricing rants from capability claims.
  - Separated single-user claims, multi-user independent convergence, and direct disagreements.

### Bias & Sample Limitations (样本局限与偏差说明)
- **Home-turf bias (主场偏差)**: The English thread was posted in `r/GeminiAI`, which naturally skews pro-Gemini. Pure praise there is discounted; **conversely, flaws pointed out repeatedly inside Gemini's own subreddit (3D/animation weakness, Gemini Chat web UI forgetting rules) carry higher signal.**
- **Missing controlled baselines**: Almost no commenter ran the exact same task under identical acceptance criteria on both models. Findings reflect everyday dev/writing workflows and should not be extrapolated blindly to massive legacy refactors or specialized math proofs.

---

## 2. Key Cross-Community Signals (中英交叉发现)

### A. Fuzzy vs. Clear Prompts = Two Sides of the Same Coin (3 independent users + 1 scope-control mirror)
- **When goals are vague / prompts are half-baked**: 3 unrelated users across Chinese and English threads reported preferring **Opus** because it reads intent better and pushes back / corrects the user when needed.
- **When the spec is locked down**: A Chinese commenter noted Opus tends to "improvise/mess around" once you already know what you want, while a daily Opus 5.6 user on Reddit independently noted **Neon stays in scope more often than Opus**.
- **Takeaway**: Opus's proactivity helps during exploration, but can become scope creep during locked-spec execution.

### B. 3D, Animation & Game Visuals: Clear Gap (4 independent users across CN + EN)
- Two Chinese commenters flagged 3D/visual/frontend design as a clear miss for Neon.
- Two `r/GeminiAI` commenters independently drew the same red line (including a concrete 3D/game prototype workflow pairing Opus 5.6 + Astra 6.3).

### C. Splitting Writing & Independent Review (Multiple independent users)
- Repeated workflow across Chinese practitioners: discuss requirements and draft/build in **Neon** (or Opus), then send the raw brief + output to **Astra (GPT 6.3)** strictly for code review, bug hunting, or flagging gaps in research writing.
- On Reddit, one user shared a similar split using **Carbon** for heavy research and auditing a year-old Claude-built Rust app (note: compared against a year-old Claude version, not Opus 5.5/5.6; Chinese feedback also included a negative cold-start code review report for Carbon, so Carbon auditing remains an open split).

### D. Separate Model Capability from Web Chat UX
- A dual Claude Max + Gemini Pro subscriber on Reddit explained they avoid Gemini Chat primarily for UX reasons (cannot add context while thinking; frequently forgets notebook rules), while still using coding agent tools like Antigravity for heavy builds.

### E. Unresolved Disagreements (Direct Conflicts — No Consensus Yet)
- **Pure coding vs. non-coding**: Inside the same Reddit thread, one user called Neon best value for pure coding while giving non-coding to Opus 5.5/5.6; another said Opus writes better code in most cases while Neon wins all-around and on Android apps.
- **Opus 5.5 vs. 5.6**: Several English commenters explicitly separated 5.5 and 5.6—seeing Neon as equal/better than 5.5, while trailing or trading blows with 5.6 depending on task.
- **Heavy math/physics reasoning**: Domain feedback favored GPT 6.3 or Carbon over conversational smoothness.

---

## 3. Planned Self-Test Check-In (`2027-01-12`)

- **Setup**: Same agent harness (eliminating web UI variance), one real completed task with hidden final output, run twice: (1) half-baked rough prompt, (2) locked-boundary spec.
- **Metrics**: Missed requirements, out-of-scope edits / unsupported claims, and minutes spent hand-editing to shippable.
- **Result**: *Pending (`2027-01-12`). Will be appended here without altering the original `2026-12-29` call.*
