# eider-markdown

**Markdown to safe HTML for [Eider](https://github.com/eider-lang/eider-lang) programs: a subset of CommonMark, plus GitHub's tables.**

[Reference](docs/reference.md) · [Development](docs/development.md) · [Changelog](CHANGELOG.md)

> [!WARNING]
> **Alpha.** The API changes with Eider's minor versions. It has had no outside security audit.
> It is a subset of CommonMark: some documents render differently than on GitHub ([Limits](#limits)).

- **Raw HTML never gets through.** Every `<`, `>`, `&`, `"` and `'` of the source is escaped.
- **No script links.** `javascript:`, `vbscript:` and `data:` destinations render as text.
- **The document as data.** List its links, headings and code blocks with their source lines, for a link checker, a table of
  contents or tests of the code in your docs.
- **Yours to adjust.** Rewrite link destinations, highlight code, or turn heading anchors off.
- **Callouts.** A block quote that starts with `**Note:**`, `**Warning:**` or `**Tip:**` becomes one.
- **No capabilities.** It is pure Eider: it can't open a file or a socket.

## Get started

You need [Eider](https://github.com/eider-lang/eider-lang#get-started) 0.12. In a project (`eider new app` makes one):

```sh
eider add markdown --git https://github.com/eider-lang/eider-markdown.git --version 0.14.0
```

The package uses nothing, so it needs no grants in `eider.toml`. Then `import markdown`.

## Examples

### A whole document

```rust
import std.utf8
import markdown

fn main() uses io {
    let text = """
        # Hello

        Some *text* with a [link](https://example.com) and <b>raw HTML</b>.

        [click me](javascript:alert)
        """
    print(utf8.lossy(markdown.to_html(text.bytes())))
}
```

```text
<h1 id="hello">Hello</h1>
<p>Some <em>text</em> with a <a href="https://example.com">link</a> and &lt;b&gt;raw HTML&lt;/b&gt;.</p>
<p>click me</p>
```

### Look inside, and rewrite links

```rust
import std.utf8
import markdown

fn main() uses io {
    let doc = markdown.parse("# Guide\n\nSee [setup](setup.md).\n\n## Setup steps\n".bytes())
    for h in markdown.headings(doc) {
        print("line {h.line}: {utf8.lossy(h.text)} (#{utf8.lossy(h.anchor)})")
    }
    for l in markdown.links(doc) {
        print("line {l.line}: links to {utf8.lossy(l.href)}")
    }

    let mut options = markdown.options()
    options.anchors = false
    options.hrefs.insert("setup.md".bytes(), "/docs/setup.html".bytes())
    print(utf8.lossy(markdown.html(doc, options)))
}
```

```text
line 1: Guide (#guide)
line 5: Setup steps (#setup-steps)
line 3: links to setup.md
<h1>Guide</h1>
<p>See <a href="/docs/setup.html">setup</a>.</p>
<h2>Setup steps</h2>
```

## What is in the box

| Function | What it does |
|---|---|
| `to_html` | A whole document to HTML |
| `parse`, `html`, `options` | Parse once, then render with your options |
| `links`, `headings`, `code_blocks`, `title`, `summary` | What a document has |
| `inline_html`, `escape`, `anchor` | The parts: one line of text, HTML escaping, heading anchors |

The [reference](docs/reference.md) lists the Markdown it reads. It is used by eider-lang (eider-doc).

## Limits

Not supported:

- raw HTML (always shown as text)
- reference links and definitions
- indented code blocks (an indented line is paragraph text)
- entity and numeric character references (`&amp;` is shown as written)
- email autolinks, and GFM's strikethrough, task lists and bare-URL autolinks

A code highlighter that you put in `Options.code` returns HTML that is written as it is, so it must escape the code itself
(`markdown.escape` does that).

## Development

```sh
sh scripts/build.sh     # fetch the dependencies, check every module
sh scripts/test.sh      # build, then run the tests
```

[docs/development.md](docs/development.md) says how the scripts choose a toolchain and how versions work.

## License

Copyright 2026 klxdev. Licensed under the [Apache License, Version 2.0](LICENSE).
