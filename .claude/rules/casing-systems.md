---
paths:
  - "docs/*.mdx"
  - "docs/**/*.mdx"
  - "docs/**/**/*.mdx"
---
# Casing
When it applies: all text in docs pages.
## Rules
- Body text and headings use sentence case. Product feature names are written in sentence case in body text: "webhook retries."
- Interface labels use Title Case, with short words such as "and," "or," and "to" in lowercase. This covers Card titles, Step titles, tab labels, and the page title in frontmatter.
- Don't fix a body text problem by switching to Title Case, and don't fix an interface label by switching to sentence case.
## Good examples
- Body text: "The migration utility opens."
- Card title: "Import TPay Lite Data"
## Bad examples
- Body text: "The Migration Utility opens."
- Card title: "Import TPay Lite data"