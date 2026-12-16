---
name: theostack-answer
description: "Use when answering a theological question from the Theostack library: search first, read the passages, shape the answer for the reader, cite each source."
---

# Answer from the Theostack library

The Theostack server's instructions apply throughout. This skill adds the steps.

1. **Know the reader.** Call `get_my_profile()` once per conversation. Set depth and examples by role, setting and teaching level. An empty profile means a general reader.
2. **Search first.** Call `search(query=…)` with the question in plain words. When the question names a tradition, topic or person, narrow with `tradition=…`, `topic=…` or `author_ids=…`. If the results miss the point, reword and search again. Stop after three searches that add nothing new.
3. **Read before you rely on a passage.** A search result is an excerpt. Call `fetch(id=…)` with its id to read it with its neighbours, or add `page_range=…` to follow a longer argument.
4. **Scripture.** Get the text with `bible_passage(reference=…)`.
5. **Shape the answer.** Answer the question directly in two or three sentences. Then give the support, source by source. End with where to read further: work and page. Match the length to the question.
6. **Cite.** Cite each passage by its `citation` value, as given. A passage from the reader's own uploads is their upload, not a Theostack source. If the library has nothing on the question, say so.
