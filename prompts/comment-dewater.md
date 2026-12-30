# Community Comment De-Watering Prompt (跨社区评论去水筛选提示词)

Use this prompt when summarizing raw Reddit / HN / X / Xiaohongshu / Zhihu threads so the AI doesn't turn hype or single anecdotes into fake consensus.

---

## 中文版
```text
围绕“<你的具体问题，例如：Neon 能否接替 Opus 的哪些工作>”，逐条阅读评论和明确关联的回复。
筛选规则：
1. 排除作者自己的总结、工具推广整条发言、公司本身的异常行为/政策口水、纯额度和价格争论、个人情绪/立场偏向，以及没交代任务的纯好坏表态（如“吊打”“拉跨”），只聚焦模型在真实任务里的表现。
2. 把同一人在同一段讨论中的多次发言合并计为 1 组经验，保留原文编号；点赞数不算额外独立样本。
3. 先找直接比较两者的经验，再单列其他模型参与的分工。每条写明：具体任务、做法/载体、可观察结果、以及没有说明的条件。
4. 只在同一种任务和同一验收标准下比较；严格分清“单人偏好”“多人独立提及”“直接分歧”和“同条件对照”。
5. 主动指出社区的主场偏向（例如某模型官方版块）和结论不适用的范围；单独列出反例。
6. 没有证据就留空，绝不把一人的工作流推广成共识。最后给出可复用的动作，并把你自己补充的步骤明确标出来。
```

## English Version
```text
Review every comment and linked reply around "<your concrete question, e.g., which real workflows can Neon replace Opus in>".
Filtering rules:
1. Exclude OP summaries, promotional plugs, vendor antics/policy drama, pure pricing/quota rants, personal bias, and content-free takes ("way better", "trash", memes) that state no task—focus strictly on actual model performance in real work.
2. Merge multiple comments by the same user in one discussion into a single experience; keep original comment IDs. Upvotes do not count as independent samples.
3. Prioritize direct comparisons first, then list multi-model workflows separately. For each usable report, record: task type, workflow/harness used, observable outcome, and unstated conditions.
4. Only compare within the same task type and acceptance bar. Explicitly separate single-user anecdotes, independent multi-user convergence, direct disagreements, and controlled side-by-side tests.
5. Call out home-turf community bias and limits on extrapolation; always include concrete counterexamples.
6. Leave gaps blank where evidence is missing—never generalize one person's workflow into consensus. Label any recommendations you infer separately from direct user evidence.
```
