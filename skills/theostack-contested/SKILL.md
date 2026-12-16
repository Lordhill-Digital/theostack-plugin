---
name: theostack-contested
description: "Use when a question is disputed among Christian traditions: search each view in its own terms and present them without a verdict."
---

# Survey a contested question

The Theostack server's instructions apply throughout. This skill adds the steps.

1. **Name the views.** List the positions that Christian traditions actually hold on the question, usually two to four. Use each side's own name for its view.
2. **Search each view in its own terms.** Call `search(query=…)` once per view, worded the way its defenders word it, not the way its critics do. To reach a tradition's own writers, get its slug from `list_terms(kind="tradition")` and pass `tradition=…`.
3. **Read the strongest case.** Call `fetch(id=…)` on the passages that carry each view's main argument.
4. **Scripture.** Get the texts each view relies on with `bible_passage(reference=…)`. Say which texts each side reads differently, and how.
5. **Present without a verdict.** Give each view the same structure and care: what it holds, its main reasons and texts, and its answer to the others. Do not rank them or pick a winner. If the reader's profile names a tradition, you can say which view it holds, but keep the survey even.
6. **Cite each view** by its sources' `citation` values. If the library is thin on one side, say so rather than filling that side from memory.
