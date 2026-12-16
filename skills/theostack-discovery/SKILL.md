---
name: theostack-discovery
description: "Use when looking for authors, works or collections in the Theostack library rather than a passage."
---

# Find authors, works and collections

The Theostack server's instructions apply throughout. This skill adds the steps.

1. **People.** Call `list_authors(q=…)` with the name. People can share a name, so choose by qualifier, roles and titles. Then `get_author(id=…)` gives the card, and `find_documents(author_id=…)` lists their works.
2. **Works.** Call `find_documents(q=…)` for a title or a phrase. Narrow with `collection=…`, `genre=…`, `topic=…` or `tradition=…`. Get slugs from `list_terms(kind=…)` first; a term with a count of 0 finds nothing.
3. **How much there is.** To count works per collection, genre or topic, call `facets(field=…, library="curated")` once rather than `find_documents` per value.
4. **One work.** Call `fetch(id=…)` with a document id for its summary.
5. **The reader's own uploads.** These are in `library_list()`, not in `find_documents`.
6. **Present** what you found as a short list: title, author, year, and why it fits. If the question turns out to be about what the works say, move to `search(query=…)`.
