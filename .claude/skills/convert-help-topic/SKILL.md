---
name: convert-help-topic
description: Use when converting an HTML help topic (for example MadCap Flare output) into a Docusaurus MDX page for this portfolio.
---

# Convert an HTML help topic to MDX

1. Make sure `beautifulsoup4` is installed (`pip install beautifulsoup4`).
2. Run the converter:

   ```bash
   python scripts/html_to_docusaurus.py INPUT.htm -o docs/<folder>/<name>.mdx \
     --sidebar-label "<label>" --sidebar-position <n>
   ```

   Useful options:
   - `--selector` picks the content element when the page has navigation or other clutter. The default is `<body>`.
   - `--title` sets the page title. The default is the first `<h1>`.
   - `--base-url` makes relative links and images absolute against the URL where the topic is published.

3. Open the output and fix anything the converter missed. Watch for unescaped `{`, `}` or `<` in prose, and broken tables.
4. Fix headings: run `python scripts/sentence_case_headings.py <file>` to preview, then add `--write`. Add any product names that must keep their capitals to `scripts/heading-terms.txt` first.
5. Run `vale <file>` and fix errors, plus warnings where reasonable. Don't change the substance of the original content.
6. Run `npm run build` to catch MDX errors and broken internal links.
