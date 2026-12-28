# eider-markdown: reference

The [README](../README.md) has the introduction and complete examples.

- ATX and setext headings, paragraphs, emphasis, code spans, links, autolinks, images,
  lists, block quotes (with `**Note:**`/`**Warning:**`/`**Tip:**` callouts), thematic
  breaks, fenced code blocks and GFM tables.
- `markdown.to_html(bytes)` for a whole document; `parse` then `html` with `Options` to
  rewrite link destinations or highlight code; `links`, `headings`, `code_blocks`, `title`
  and `summary` list what a document has.
- Every `<`, `>`, `&`, `"` and `'` of the source is escaped; `javascript:`, `vbscript:` and
  `data:` destinations render as text.

It is the subset eider-lang's documentation site uses (its `docs/site/CONTRACT.md`).

Used by: eider-lang (eider-doc).
