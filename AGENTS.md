# AGENTS.md

Gareth Power's documentation portfolio, built with Docusaurus 3 and published to GitHub Pages at https://garethpower.github.io/portfolio/.

Most work here is writing and editing docs, not code. Treat prose quality as seriously as build correctness.

## Commands

- `npm install` installs dependencies. Requires Node 20 or later (CI uses 22).
- `npm run start` starts the dev server with live reload.
- `npm run build` creates a production build in `build/`. It fails on broken internal links (`onBrokenLinks: 'throw'`).
- `vale docs` lints the docs with every alert level. CI fails only on errors, but fix warnings where you reasonably can.
- `vale sync` downloads the Vale style packages after a fresh clone.

Before you finish a docs change, run `vale` on the files you touched and run `npm run build`.

## Layout

- `docs/` holds all portfolio content as `.mdx`. The sidebar is generated from the folder structure (`sidebars.js`).
  - Order pages with `sidebar_position` front matter and set sidebar text with `sidebar_label`. Folders use `_category_.json`.
  - Numeric prefixes in file and folder names (for example `docs/RAG Project/2. Solution Development/`) also control order. Keep them.
- `openapi/openapi-sample.yaml` is a sample API spec for a fictional product, rendered by `redocusaurus` at `/api/tagomi-commerce/`.
- `src/` holds the home page and custom CSS.
- `static/` holds images and other static assets.
- `scripts/` holds Python helpers:
  - `sentence_case_headings.py` fixes headings flagged by Vale's `Microsoft.Headings` rule. It previews by default and changes files only with `--write`. Names that must keep their capitals go in `scripts/heading-terms.txt`.
  - `html_to_docusaurus.py` converts HTML help topics (for example MadCap Flare output) to MDX. It needs `beautifulsoup4`.
- `.github/workflows/deploy.yml` is the CI pipeline. On every push to `main` it runs Vale (error level), Lychee (external links) and build plus deploy. Deploy waits only for Vale.

## Writing style

Vale enforces the Microsoft style guide and write-good rules (`.vale.ini`).

- Use sentence-case headings, apart from the proper nouns listed in `scripts/heading-terms.txt`.
- Use Irish/British spelling (for example "Centre", "capitalised").
- Prefer active voice, plain words and short sentences.
- `Microsoft.Contractions` is a warning, not an error.
- Add product names and accepted jargon to `.github/styles/config/vocabularies/Portfolio/accept.txt`, not inline Vale comments. Entries are regexes, so `(?i)` makes one case-insensitive.
- Introduce every list with a complete sentence that makes sense without the list. Don't start a sentence in the introduction and finish it in the list items, because that structure doesn't translate well into some languages.
  - Bad: "The payrolls must also:" followed by "- be in the same folder".
  - Good: "Make sure that the payrolls are set up as follows:" followed by "- They are in the same folder."
- Make each list item stand alone. Use a complete sentence, or a noun phrase in a list of things, such as the items a migration copies.
- The Vale rule `Portfolio.ListItems` flags list items that start with a lowercase letter or end in ", or" or ", and". It can't judge whether an introduction is complete, so check that yourself.

## Content rules

- Sample pages under `docs/samples/` reproduce or embed the author's published work (some through iframes to external help sites). Don't rewrite their substance. Fix only formatting or Vale issues unless asked.
- Lychee checks external links in CI. Don't add links you haven't checked.
- MDX is JSX. Escape `{`, `}` and `<` in prose, and close every HTML tag.

## Git

- Work goes straight to `main`, and every push deploys the live site. Commit or push only when asked.
- Never commit `.mcp.json`, `build/`, `.docusaurus/` or `node_modules/`.

## Confirm before destructive actions

- Don't delete files, undo large changes, commit, push, or change many files at once unless I've approved that action in my current message.
- Approval from an earlier message doesn't carry over.
- Reading, searching, checking status, and showing diffs never need approval.

### Before you finish
- No destructive action should ever run without my approval in my current message.

## Source of truth

- Take facts only from the sources listed in the job brief, in strict adherence to the order of precedence specified in the job brief.
- Never use general knowledge about similar products as a source.
- If a fact isn't in the sources, write NEEDS_HUMAN followed by a short note, and list every NEEDS_HUMAN in your summary.
- When two sources disagree, follow the higher one and tell me.
### Good example
"Waypoint waits NEEDS_HUMAN (confirm the wait time with the API team) before each retry."
### Bad example
A prerequisite, data type, task, error or warning that appears in no source.
### Before you finish
- Every new fact can be traced to a source in the job brief.
- Every information gap is marked NEEDS_HUMAN.