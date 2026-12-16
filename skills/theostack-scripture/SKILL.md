---
name: theostack-scripture
description: "Use when studying a Bible passage: read the text, compare translations and cross-references, and present commentary as commentary."
---

# Study a passage

The Theostack server's instructions apply throughout. This skill adds the steps.

1. **Read the text.** Call `bible_passage(reference=…)`. Read enough of the surrounding chapter to know the context.
2. **Compare translations** when the wording matters: `bible_parallel(reference=…, versions=…)`. Call `bible_versions()` if you are not sure which translations exist.
3. **Follow the connections.** Call `bible_passage(reference=…, cross_refs=true)` or `get_cross_references(reference=…)`. Use the best-voted references, and read any you build on.
4. **Find commentary.** Call `search(query=…)` with the reference and its main theme. To keep to commentaries, pass `genre="commentary"`. Read the passages you use with `fetch(id=…)`.
5. **Present.** Give the text first, then what it says in its context, then what the commentators say, each named and cited by its `citation` value. Keep the line between the text and the commentary clear.
