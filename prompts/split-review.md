# Write/Review Split Prompt & 1-Task Self-Test Checklist

---

## 1. Read-Only Independent Review Prompt (写审分离审查指令)

Use this when passing a draft, plan, or code diff from your builder model (e.g. Neon / Opus) to a separate reviewer model (e.g. Astra / GPT 6.3).

### 中文版
```text
下面是我的【原始需求/原始材料】和另一模型产出的【初稿/代码改动】。
请你只做只读审查，不要直接重写全文或替我大改代码。只逐条输出三类问题，每条标明具体位置和理由：
1. 缺依据或越界：哪句话找不到原始依据，或哪处改动超出了原始需求范围；
2. 遗漏项：原始需求里的哪条要求、约束或边界条件没有覆盖；
3. 潜在故障点：在真实运行或边界输入下，哪几处最容易出错。
如果没有问题，直接说明已核对的范围，不要为了显得认真而凑意见。
```

### English Version
```text
Below are my [Original Brief / Source Materials] and the [Draft / Code Diff] produced by another model.
Act strictly as a read-only reviewer. Do NOT rewrite the whole text or refactor the code. List only concrete findings with exact locations and reasons across three buckets:
1. Unsupported or out-of-scope: claims lacking source backing, or edits outside the requested scope.
2. Missed requirements: constraints, edge cases, or explicit requirements omitted from the output.
3. Failure modes: concrete edge cases or bugs likely to break in real usage.
If a bucket is clean, say so plainly—do not invent nitpicks.
```

---

## 2. 1-Task Retrospective Self-Test (换主力前的 1 个老任务自测法)

Before switching your primary model based on hype or benchmarks:

1. **Pick 1 real task** you previously shipped with your old model and still have the raw inputs for.
2. **Fix the harness**: run both models inside the **same** coding agent / API workflow (do not compare one model's web chat UI against another's IDE agent).
3. **Hide the final answer** and run two passes if possible:
   - Pass A: **Half-baked / rough prompt** (early exploration)
   - Pass B: **Locked-boundary brief** (clear spec & deliverables)
4. **Log only 3 hard numbers** (ignore vibes):
   - How many explicit requirements were missed?
   - How many out-of-scope edits or unsupported claims occurred?
   - **How many minutes did you spend hand-editing the output to shippable quality?**
