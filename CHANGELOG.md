# Changelog

_Author: Julien (Éole) Avarre (<hi@eole.me>)_

All notable changes to the Jobby project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **The whole repository is Prettier-clean, and CI checks it.** One formatting
  commit over 60 files, checked to change nothing else: JS, CSS and JSON minify
  or parse identically, YAML loads to the same data, HTML keeps the same markup
  and text, and the seven `toolkit/` tests pass. `.prettierignore` leaves out
  content Prettier would alter (the AI prompts, the samples, `whatsnew`), the n8n
  exports rewritten by `sync_n8n.py`, and `package-lock.json`. Line endings stay
  as each file had them (`endOfLine: auto`).

### Security

- **The LinkedIn bookmarklet no longer carries the webhook token.** It used to
  bake the token into its own code and pass it in the query string of
  `bookmarklet-helper.html`, so it landed in Traefik's access log, in Axiom and
  in the browser history. The helper now reads `prod_webhook_token` (or
  `dev_webhook_token`) from the editor's localStorage, which the Developer panel
  fills, and the bookmarklet sends its job data after `#`, which never reaches a
  server. A token rotation no longer means reinstalling the bookmarklet: saving
  the new value in the panel is enough. Old bookmarklets still work, with the
  saved token, and their address is rewritten without it. With no token saved in
  the browser, the helper says so instead of failing on a 403.

### Changed

- **Vector classifies every log line before Axiom sees it.** Each monitor and
  the Telegram relay used to decide "is this an error?" with its own string
  matching, so a scanner asking for `/fail` counted, nginx's 404s counted, and
  n8n's schema warnings fired the error-spike monitor all day on 2026-11-17.
  A `classify` transform now adds `log_source`, `level` (error, warn, info,
  debug), `category` (http, scan, platform, noise, app), `noise`, the request
  fields (`http_status`, `http_method`, `http_path`, `http_host`) and, for
  warnings and errors, a `signature` that groups the same failure under one
  key. A 5xx is an error, a 4xx a warning, a 4xx on a scanner path (`.php`,
  `/wp-`, `/.git`, `/.env`…) is scan noise, and so is a crawler's GET on an n8n
  webhook.
- **Two kinds of line no longer leave the VPS.** n8n's "Recursive reference
  detected", printed twice per call to its MCP server, and Traefik's 2xx
  `/healthz` probes: 1,772 of 21,876 lines in the week to 2026-11-17, none of
  them ever informative. 13 new tests in `docker/vector.tests.yaml` cover the
  rules; `make vector-test` passes, 19 of 19.

### Security

- **The webhook token leaked in August is rotated.** The n8n credential that
  guards `cv-factory`, `jobby-pdf` and `jobby-sync` is now `jobby-token`, with
  a new value kept in Doppler as `JOBBY_WEBHOOK_TOKEN`; the old credential is
  deleted, so the published value is refused. `toolkit/sync_n8n.py` gains a
  generic `--rotate-credential` command (create, rebind, push only the
  workflows concerned, delete the old one) that never prints the value. The
  callers take the new value by hand: the Developer panel of the editor, which
  regenerates the bookmarklet, and the Notion buttons calling `jobby-pdf`.

---

## [1.17.3] - 2026-10-03

### Security

- **The n8n owner's e-mail address is gone from the exported workflows.** Every
  file under `n8n/` carried a `shared` block naming the instance owner, with
  their e-mail, and an `activeVersion` copy of the nodes; neither is
  configuration and the push never sent them. Both are removed, and
  `sync_n8n.py` drops them on every backup, along with `pinData`. The address
  stays in the git history.

### Changed

- **Code comments are in English.** The Code nodes of the jobby workflows, the
  Vector configuration, the bookmarklet source and the production compose file
  still carried French comments. Comments only, no logic changed; the Vector
  tests pass unchanged.

---

## [1.17.2] - 2026-10-03

### Fixed

- **The ATS check recognises section headings in every language.** It matched
  a hard-coded, mostly English list, accents included, so a French resume
  headed "Expérience" and "Compétences" was told to use standard section
  headings. The names now live in each locale file (`ats.section_keywords`),
  the check accepts those of every supported language, since a resume is not
  always written in the interface language, and compares without accents or
  case. `npm run test:ats` (`toolkit/test_ats_headings.js`) pins it; the
  French and German cases fail on 1.17.1.

### Changed

- **The AI prompt is shown before it is copied.** The _AI prompt_ buttons (editor
  header, empty editor, About) used to copy it unseen. They now open a window
  with the full text, a copy button under it and a link to the Markdown help:
  nobody should paste into an AI a prompt they have not read. The Help guide
  keeps its inline copy, next to the text. Telemetry gains `ai_prompt_viewed`.

---

## [1.17.1] - 2026-10-03

### Security

- **Pinned execution data is gone from the exported workflows.** Two files
  under `n8n/` carried the request an execution had been pinned with: real
  headers, and in `jobby-linkedin-to-notion-prod.json` a bearer token, public
  since 2026-08-27. The `pinData` of every export is now emptied, the
  `todel_*` quarantine files are deleted, and `sync_n8n.py` strips `pinData`
  on every backup so it cannot come back. The token itself has to be rotated:
  deleting it from the tree does not remove it from the history.

### Changed

- **What's New reads like release notes.** Every version has a title that
  says what it brought, instead of seventeen "Jobby Update" headings, a plain
  date, and no contact line.
- **`.env.example` points at `n8n.example.com`**, not at the author's instance.
- Credits: Maroun Boutanos's name is spelled right, in every language.

---

## [1.17.0] - 2026-10-02

Getting a CV into Jobby no longer requires knowing Markdown. The editor carries
a ready-made prompt for ChatGPT, Claude or Gemini, and understands the answer
they give back. The Markdown tutorial itself was hard to find (About, or the
small link above the editor); the ways in now show up where they are needed.

### Added

- **A ready-made AI prompt.** The _AI prompt_ button in the editor header copies
  a prompt, in the interface language, that asks ChatGPT, Claude or Gemini to
  return a CV in the exact Markdown Jobby renders: name, bold title,
  `[CONTACT : …]` line, summary quote, `##` sections, `###` reserved for the
  sidebar, one bold line per job, `:accent[…]` and `:muted[…]`. The answer comes
  in a single code block, so the chat's own copy button grabs it whole. Seven
  languages, in `public/ai-prompt*.md`, aligned with `public/sample.md`.
- **The empty editor says what to do.** After Clear, a card in the editor offers
  the sample, the AI prompt and a link to the Markdown help, instead of a bare
  placeholder. It disappears at the first keystroke; a click beside it still
  lands in the text.
- **An AI answer pasted whole is cleaned up.** When the pasted text holds a code
  block that starts with a level-1 heading, or is nothing but one code block,
  only its content goes into the editor: the sentence before and the list of
  missing information after are left out. A toast says so, and Ctrl+Z reverts.
  Ordinary pastes, and a code block in the middle of a text, go in untouched.
- **The prompt in the Help and About modals.** The Help guide shows the full
  prompt with a copy button where it used to suggest asking for "MD format";
  the AI card of the About window gets the same button.
- **`npm run test:prompt`** (`toolkit/test_ai_prompt.js`): the copy buttons in
  the header, the empty editor and the Help guide, the empty-state card, the
  paste cleanup in both directions (CRLF and `~~~` fences included), and the
  French prompt under `?lang=fr`. Fails on 1.16.0, where none of this exists.
- Telemetry: `ai_prompt_copied`, with its `source` (header, empty_state, help,
  about), and `paste_unwrapped`.

---

## [1.16.0] - 2026-09-19

Nothing changes in the editor. This release is the Vector image, which ships
every container log and telemetry event on the VPS to Axiom, after an audit of
what actually arrived there.

### Changed

- **Visitor IP addresses no longer reach Axiom in full.** Every nginx access
  line from www and backdrop-studio ended with the visitor's real address, taken
  from X-Forwarded-For. Vector now truncates it before it leaves the VPS: the
  last IPv4 octet becomes 0, an IPv6 address keeps its /48. A scan can still be
  told from a visitor; a person can no longer be named.
- **A stack trace is one event again, not one per line.** A single n8n webhook
  error arrived as 6 events and an improv DOMException as about 15, and each
  fragment counted towards the "Error spike" monitor on its own, so one error
  could trip it. A line starting with whitespace now continues the event above.
- **`environment` has one spelling for production.** Producers sent `prod`,
  `prd` and `production`; ingest folds them to `prod` (and `development` or
  `local` to `dev`). An event without the field still gets none.
- **The PDF workflows send `event_type`, not `action`**, and `prod` rather than
  `production`: the platform vocabulary at the source, not only at ingest.

### Added

- **`make vector-test`**: validates `docker/vector.yaml` and runs the unit
  tests in `docker/vector.tests.yaml`, on the Vector version the image pins.
  CI runs it before building the Vector image, so a VRL regression can no longer
  be published as `:latest` and pulled by `deploy-infra`.

## [1.15.1] - 2026-09-19

### Fixed

- **The Save menu could not be clicked.** The panel headers' backdrop blur
  makes each of them a stacking context, so their dropdowns were painted under
  the panel body: the Save menu opened behind the editor, and a click on Save,
  Save As or Open landed in the text. The page format menu (Expert Mode) had the
  same defect. Only Ctrl+S worked. This likely explains why no file was ever
  saved or opened in the telemetry.
- **Bracket marks took too long to show and an extra `]` was hard to see.** The
  delay drops from about 1.1s to about 0.5s after the last keystroke, and an
  extra `]` gets a tinted background like an unclosed `[`.

### Added

- **`npm run test:menus`** (`toolkit/test_header_menus.js`): a real mouse click
  on every header menu option. It fails on 1.15.0 for the four options fixed
  here.

---

## [1.15.0] - 2026-09-19

### Added

- **The editor marks unbalanced brackets as you write.** After a typing pause,
  an unclosed `[` turns red, an extra `]` magenta with a wavy underline, and a
  link missing its closing `)` is flagged at its `(`. Square brackets are
  checked everywhere; parentheses only in links, never in ordinary text. Checked
  block by block, with code and escaped brackets skipped. Only colour,
  background and underline change, so the caret stays aligned.
- **`npm run test:brackets`** (`toolkit/test_bracket_highlight.js`), fifteen
  cases covering these rules. Against 1.14.6 it fails the six that expect a
  mark.

---

## [1.14.6] - 2026-09-19

### Fixed

- **File names no longer reach telemetry.** Open and Save events sent the file
  name, and the default one is the candidate's own name, while the About modal
  promises that no name is collected. None had reached Axiom yet.
- **The help modal showed a raw translation key** (`help.practices_title`),
  missing from all seven locales.
- **`npm run lint` never linted `public/app.js`**: its unquoted glob skipped
  every file at the root of `public/`. It is quoted now, and the eleven warnings
  it surfaced are cleared.

### Changed

- **"Save" says "Download" where it cannot save.** Without the File System
  Access API (Firefox, Safari), saving only downloads a new copy each time: the
  button now says so, "Save As" is hidden, and the message says where the copy
  went.
- **`ats_check` is sent only when the score changes.** It fired after every
  typing pause and made up 88% of all telemetry events.
- **`ARCHITECTURE.md` describes the actual telemetry path**, Vector to Axiom,
  instead of the n8n-to-Notion one retired in 1.13.0.

### Added

- **`npm run test:contact`, `test:contrast` and `test:overlay`** for the three
  non-regression tests in `toolkit/`.

---

## [1.14.5] - 2026-09-19

### Fixed

- **The caret drifted away from the text in the editor.** The editor is a
  transparent textarea over a highlighted copy of the text. The copy hid its
  scrollbar in a way that also removed the room reserved for it, so it had 6px
  more width than the textarea. At some editor widths, a long line wrapped one
  line earlier under the caret than on screen: the caret showed on a line that
  looked empty, and every line below was offset by one. The defect predates
  1.14; it surfaced on the sample's contact line. Both layers now keep the same
  width.

### Added

- **`toolkit/test_editor_overlay.js`**, which sweeps the editor width in both
  themes and checks that both layers wrap alike and scroll together. Against
  1.14.4 it fails at every width tested.

---

## [1.14.4] - 2026-09-19

### Fixed

- **Low-contrast text across the UI, in both themes.** Most status colours had
  been tuned for the dark theme only. Measured against the real background, the
  light theme had the checklist's pass and fail entries at 1.4:1 and 1.9:1, the
  panel indicators at 1.6:1 and 2.1:1, and muted text at 3.9:1; its modals were
  a dull grey-blue, their card being 70% opaque over a near-black overlay. The
  dark theme had muted text at 3.7:1 and accent violet at 3.1:1 in the help
  modal. Every visible text now measures at least 4.5:1 (WCAG AA) in both
  themes, main UI and all four modals.

### Added

- **`toolkit/test_contrast.js`**, a contrast audit of every visible UI text in
  both themes, modals included. Run it against a local server (`BASE_URL`
  overrides the address). Against 1.14.3 it reports 117 low-contrast elements.

---

## [1.14.3] - 2026-09-19

### Fixed

- **The unclosed-contact warning was unreadable in light mode.** It reused the
  dark theme's amber text, which measured 3.2:1 on the light theme's panels,
  below the 4.5:1 WCAG AA threshold; the ATS checklist's info entries had the
  same problem at 3.8:1. Light mode now uses a darker amber and a solid pale
  background for the warning: 6.4:1 and 5.3:1. Dark mode is unchanged.

---

## [1.14.2] - 2026-09-19

### Fixed

- **A "]" typed on the next line closes the contact line again.** 1.14.0
  bounded the contact line to its own line so that a missing bracket could not
  swallow the resume, but it stopped at the first line break. A line closed on
  the next line of the same paragraph (the natural fix after the unclosed-line
  warning) and contact values spread over several lines both rendered as raw
  text, and the warning claimed the line was unclosed when it was not. The
  bound is now the paragraph or block.

### Added

- **`toolkit/test_contact_line.js`**, nine Playwright non-regression cases for
  the contact line, including the original report and this regression. Run it
  against a local server (`BASE_URL` overrides the address). Against 1.14.1 it
  fails exactly the two cases fixed here.

---

## [1.14.1] - 2026-09-15

### Security

- **POST bodies are capped at 5 MB.** `/api/pdf`, `/api/verify-token`,
  `/api/telemetry` and `/api/feedback` accumulated the request body without any
  limit, so an oversized or malicious payload grew the server's memory
  unbounded. They now answer `413 Payload Too Large` past `MAX_BODY_SIZE`
  (5 MB by default, overridable through the environment), and `400` on a
  stream error.
- **New-tab links no longer expose the editor.** Links opened with
  `target="_blank"` in the about modal and the Markdown help carry
  `rel="noopener noreferrer"`, so the opened page cannot reach back through
  `window.opener`. Links inside the resume open in the same tab and were never
  exposed.

### Changed

- **Bookmarklet labels in `INSTALL.md`** now match the developer modal:
  "💼 Sync to Jobby (Active)" and "🧪 Sync to Jobby (Test)".

---

## [1.14.0] - 2026-09-15

### Fixed

- **An unclosed contact line swallowed the whole resume.** The `[CONTACT : …]`
  pattern ran over the entire compiled HTML and matched up to the next `]`
  anywhere in the document, so deleting one closing bracket pulled the summary,
  the experience and the projects into the small contact box. A contact line now
  ends at its own line: without its bracket it stays raw text, and the rest of
  the resume renders normally.
- **Jobby syntax was interpreted inside code spans.** `:accent[…]`, `:muted[…]`
  and `[CONTACT : …]` were converted even between backticks, so the sample's own
  formatting guide displayed raw `<span class="resume-accent">` markup and a
  second contact bar.
- **A trailing separator left a dangling `•`** at the end of the contact bar.

### Added

- **Unclosed contact line warning.** A notice above the preview sheet, shown
  after a pause in typing, plus an entry in the ATS checklist. The syntax is
  reported, never corrected silently. The notice sits outside the sheet, so it
  cannot reach the PDF.
- **Template placeholder check.** The ATS checklist lists placeholders left from
  the samples (`example.com`, `your-profile`, `perdu.com`…), which would
  otherwise go out as dead links.
- **`•` and `·` as contact separators**, alongside `|`. The samples now use `•`,
  so the line as typed already looks like the rendered bar.
- **The 2-column rule in the Markdown help** (`##` main column, `###` sidebar).

### Changed

- **The samples no longer embed a formatting guide.** The `💡 FORMATTING
DIRECTIVES` section sat between real sections, and clearing it meant deleting
  skills, education and languages along with it. The syntax lives in the
  Markdown help instead.

---

## [1.13.0] - 2026-08-28

### Changed

- **Telemetry goes to Vector, not to n8n and not to Notion.** It used to reach a
  Notion database through an n8n workflow, at roughly 80 rows a day — Notion is
  not a time-series store, and the workflow carried a defect that made it fail on
  every event. `server.js` now posts to `http://vector:8080`, which ships to the
  Axiom `eole-telemetry` dataset, and tags the payload with
  `application: 'jobby'` so the dashboards can group by project.

  The receiving workflow is quarantined as
  `TODEL_2026-08-28_jobby - telemetry-to-notion - prod`.

---

## [1.12.5] - 2026-08-28

### Fixed

- **The telemetry sink fell back to a dataset that is about to be deleted.**
  `vector.yaml` read `${AXIOM_TELEMETRY_DATASET:-jobby-telemetry}`; that dataset
  is superseded by `eole-telemetry`. A fallback naming a deleted dataset is
  worse than no fallback: Axiom answers 404 and Vector drops every event without
  a word, which is exactly how the log rail died unnoticed for three weeks.

---

## [1.12.4] - 2026-08-28

### Fixed

- **Vector collected by compose project, not by label, so four projects shipped
  nothing.** `docker/vector.yaml` filtered on
  `com.docker.compose.project == eole-infra`, so only n8n and traefik ever
  reached Axiom — while jobby, www, trail-mapper and backdrop-studio each
  declared `vector.dev/collect=true` and were silently dropped, because nothing
  read that label. Four containers labelled and silent, two shipping without a
  label. The filter now reads `vector.dev/collect`, which is what the
  architecture documented all along.

  `vector.dev/dataset` stays unread on purpose: one log dataset, with the project
  as a field. See ARCHITECTURE.md in eoleme-infra.

---

## [1.12.3] - 2026-08-27

### Fixed

- **The feedback forward never left the container.** It targeted
  `https://n8n.eole.me/webhook/feedback`, and the VPS `/etc/hosts` maps
  `n8n.eole.me` to `127.0.1.1` — a resolution every container inherits. The
  server logged one line and stopped there:

  ```
  [Feedback] Failed to forward to n8n: connect ECONNREFUSED 127.0.1.1:443
  ```

  Now `http://n8n-server:5678/webhook/feedback`, the container name on
  `eole_shared_network`. Verified from inside the container: the internal route
  answers, the public hostname refuses. Set in Doppler
  (`prd_eole-me-jobby`), in the compose default and in the code fallback, so no
  single missing value can send it back to the unreachable address.

> A redeploy is required — the environment is injected when the container
> starts.

---

## [1.12.2] - 2026-08-27

### Fixed

- **Feedback was dropped silently when the webhook URL was unset.**
  `server.js:392` read `N8N_FEEDBACK_WEBHOOK_URL` with no fallback, and the
  guard below it (`if (webhookUrl && …)`) then skipped the call without a log
  line — a submission simply vanished. It now falls back to
  `https://n8n.eole.me/webhook/feedback`, the single intake shared by www,
  improv and jobby, and `docker-compose.prod.yml` carries the same default
  instead of an empty one.

- **`.env.example` and `ARCHITECTURE.md` still named `/jobby-feedback`**, a path
  retired in July. Anyone copying the template configured a 404.

---

## [1.12.1] - 2026-08-27

### Changed

- **Five superseded workflows moved to `TODEL_2026-08-27_…` quarantine**, each
  switched off, unused for 30 days, and with a live successor owning its webhook
  path: `Jobby - LinkedIn 2 Notion`, `Jobby - PDF - dyn`, `Jobby - sync conf`,
  `Jobby - Telemetry to Notion` and `jobby - pdf-static - prod`.

- **n8n exports refreshed and renamed.** Four active `- prod` workflows had no
  file of their own — the files bearing their names held their inactive twins.

### Known

- **`jobby - telemetry-to-notion - prod` has never run.** `server.js:291` guards
  the forward on `N8N_TELEMETRY_WEBHOOK_URL`, which is absent from Doppler, so
  the call is skipped in silence. That is currently a feature: the workflow
  wrote ~80 Notion rows a day before it stopped on 29 June. Telemetry belongs in
  Axiom, not Notion.

- **It also carries a latent defect**, proven by an end-to-end probe: the Notion
  node reads `$json.body.*`, but its input is the data-table node's output,
  which has no `body`. Fixing the plumbing without fixing the expression would
  make the first success an error.

- **`.env.example:11` still names `/jobby-feedback`**, a webhook retired last
  month. The live endpoint is `/feedback`.

---

## [1.12.0] - 2026-07-25

### Added

- **Automated Front-End Quality Pipeline**: Added ESLint (`.eslintrc.json`), Stylelint (`.stylelintrc.json`), and Prettier (`.prettierrc`) configurations.
- **i18n Locale Integrity Validator**: Added `scripts/validate_i18n.js` to automatically verify translation key parity across all 7 supported locale JSON files.
- **GitHub Actions CI Workflow**: Added `.github/workflows/ci.yml` running lint, format check, i18n validation, and build verification on push and pull requests.
- **Modern Typography**: Added Google Fonts **Outfit** typography support alongside **Inter** for display headers and badges.

### Changed

- **Glassmorphism & Frosted UI**: Enhanced `.panel-header` and modal overlays with `backdrop-filter: blur(8px)`.
- **Button & Card Micro-animations**: Added elevation micro-animations (`transform: translateY(-1px)`) and purple glow hover effects to `.btn-primary`, `.btn-secondary`, and `.control-group`.
- **NPM Scripts**: Added `npm run lint`, `npm run format`, `npm run validate:i18n`, and `npm run build` commands in `package.json`.

## [1.10.6] - 2026-06-29

### Added

- **Dynamic Atomic CV & Seeds configuration:** Added support for dynamic Notion Database ID variables for both Atomic CV and CV Seeds, bypassing n8n sandboxing environment restrictions in production.
- **Terminal Sync Commands:** Introduced `make n8n-dbs-push`, `make n8n-dbs-pull`, and `make n8n-dbs-list` commands to easily sync and compare Doppler config with n8n tables side-by-side (with ANSI color highlight warnings).
- **Auto-Formatted Database IDs:** Pasting or loading a 32-character hex database ID now automatically segments it with hyphens into standard UUID layout.
- **Split column layout for Developer Tools:** Reorganized the Developer Tools modal by widening the card and placing Webhooks and Notion Database Mappings in side-by-side columns.
- **Unified input styling:** Styled active/test webhook URL and security token inputs to match the monospace font layout of database IDs.

### Changed

- **Developer modal input styling:** Increased label font size to 13px, and set inputs to a smaller, less white monospace font layout to enhance legibility.

### Fixed

- **n8n parallel branch path error:** Changed n8n database lookup connections layout from parallel to sequential series, resolving the NodeOperationError ("No path back to referenced node") on Get CV data.

## [1.10.5] - 2026-06-29

### Added

- **Developer Tools SPA Routing:** Added support for a direct `/developer` URL path that auto-launches the Developer Tools panel.
- **Dynamic Notion Database UIDs:** Migrated all Notion Database UIDs to a dynamic n8n Data Table system, configurable directly from the Developer Tools UI.
- **Local Telemetry Bypass Flag:** Added a checkbox setting inside the Developer Tools modal to easily disable telemetry during development or local testing.

### Fixed

- **Color Swatch contrast borders:** Added 35% neutral gray borders to customizer color picker swatches, preventing them from blending invisibly on light/dark backgrounds.

## [1.10.4] - 2026-06-25

### Added

- **Direct Gotenberg PDF Download:** Implemented a direct PDF generation and download pipeline powered by Gotenberg, resolving print background and layout mismatch issues.
- **Editor Font Size Controls:** Added controls in the editor panel to dynamically adjust editor text font size.
- **Dynamic Dropdowns & Tooltips Position:** Implemented auto-adjusting drop-downs and tooltip popups to prevent screen boundary overflows.
- **Docker Image Version Querying:** Configured the deployment system to query and log pulled Docker image versions dynamically during VPS target deployment.
- **Multi-Language Synced Locales:** Fully updated translation assets, printing options, custom styles, and layouts across all 7 supported language files.
- **Workflow Tagging and Conventions in n8n:** Sanitized Notion database IDs, renamed workflows to follow standard naming conventions, and tagged all workflows with the `jobby` identifier.

### Fixed

- **Gotenberg Print Backgrounds:** Resolved layout mismatch bugs when rendering PDF files using Gotenberg.
- **n8n Public API Constraints:** Bypassed tags and active status read-only constraints in the public API when synchronizing workflow configurations, and added documentation for tag API limitations.
- **VPS Deployment Conflicting Names:** Configured deployment script to automatically remove conflicting Docker container names before restarting services.
- **Routing Mismatches:** Resolved `DOMAIN_NAME` mismatch issues for Jobby routing by introducing `ROOT_DOMAIN` fallback logic.

## [1.10.1] - 2026-06-21

### Added

- **Shareable Tutorial Routes:** Enabled direct routing to `/tutorial` and `/tutorial/` paths that automatically launch the interactive typewriter tutorial popup.
- **Dynamic Server-Side SEO:** Configured the backend Node server to dynamically generate and inject tailored SEO metadata tags (custom page title, canonical link, meta description, and social OpenGraph tags) when serving the `/tutorial` path.
- **Client-Side Navigation & Back Button State:** Implemented smooth history state pushing and popping using `history.pushState` on tutorial mount/exit and registered `popstate` event listeners to close the tutorial overlay automatically when using browser back-button navigation.
- **Responsive A4 Tutorial Sizing:** Added custom CSS media queries and height-bounding rules inside the tutorial styles to prevent modal scrolling on mobile devices and narrow viewports.
- **Locale Replication & Multi-Language Support:** Synchronized exact bold (`**`) Markdown syntax details across all newly added locale translation files (`fr.json`, `de.json`, `es.json`, `it.json`, `cs.json`, `ro.json`).
- **Expanded Design panel width:** Widened the `.controls-panel` container by 20px (width 340px, min-width 320px) to provide comfortable spacing for advanced layout options.
- **Client-side HTML Sanitization (XSS Mitigation):** Integrated **DOMPurify** to sanitize compiled Markdown HTML output before DOM injection, securing the app against XSS vulnerabilities while preserving the vital `data-token-index` sync attribute.
- **Advanced Telemetry Triggers:** Added telemetry tracking events for opening the About Modal (`'About Open'`), Help Modal (`'Help Open'`), and tutorial interactions (starting, exit, `'Tutorial Complete'`, and `'Tutorial Replay'`).

### Fixed

- **Help Link in About Modal:** Resolved a bug where the "Help Guide & Markdown Syntax" link inside the About Modal was broken after language translation by using event delegation.
- **Refined About Modal Design:** Cleaned up header layout emojis, expanded About modal width, and eliminated unwanted vertical scrollbars.

## [1.10.0] - 2026-06-21

### Added

- **Subtle Header Gradient Top Line:** Added an elegant, subtle animated gradient bar (2.5px height) at the top of the header, dynamically shifting between indigo, violet, and pink for a premium aesthetic.
- **Icon-Only Theme Toggle:** Simplified the theme toggle button in the header by removing text labels, making it completely visual.
- **Auto Theme Icon:** Implemented the classic contrast/split circle icon (`lucide-contrast`) for the system `auto` theme.
- **Localized Sample Resumes:** Created individual sample resume templates for all 5 new languages (`sample.cs.md`, `sample.es.md`, `sample.it.md`, `sample.de.md`, `sample.ro.md`) and wired the editor to load them dynamically based on the current active locale.
- **Dark Mode Option List Readability:** Added custom styling to style option elements inside `#select-lang` to prevent white text rendering over white background in dark mode dropdown list.

## [1.9.3] - 2026-06-21

### Added

- **Multi-Language Support (i18n):** Added support for 5 new languages: Czech (`cs`), Spanish (`es`), Italian (`it`), German (`de`), and Romanian (`ro`). Created matching translation files under `public/locales/` and updated the header dropdown selection menu.
- **Axiom Docker Dashboard Upgrades:** Updated APL query configurations for the `n8n` dashboard (`63794d3a-2e77-47e8-af4f-fd6cd662620c`) to support unstructured log formats across all docker project containers (`jobby-editor`, `gotenberg`, `n8n-server`, `traefik-n8n`), showing log volumes, error logs, and stream distribution.
- **Persistent Telemetry and Privacy:** Added persistent session ID in local storage and updated the GDPR privacy disclosures in the About modal.

### Changed

- **Code Refactoring:** Refactored `syncStyleConfigFromUI` and `handlePresetRename` in `public/app.js` using Javascript object maps for cleaner and more maintainable control mappings instead of cascade `if` statements.

## [1.9.2] - 2026-06-21

### Added

- **Non-Intrusive Dynamic Toaster:** Replaced the single static bottom-center toast notification element with a dynamic, bottom-right stacking `#toast-container` wrapper. Notifications are appended as separate cards, supporting multiple simultaneous messages, automatic classification (Success, Error, Warning, Info) with custom icons and left-border indicators based on text content, and manual close buttons (`×`).
- **Refined Vertical Sweep Icon:** Integrated a new vertical broom icon design for the clear button (`#btn-clear`) featuring a centered handle, collar, geometric sweep brush outline, bristle texture slits, and dual sparkles, optimized for clean vector rendering.

### Changed

- **Page Format Alert:** Migrated the manual DOM manipulation for page format warning alerts in `public/js/print.js` to use the unified `showToast` utility.

## [1.9.1] - 2026-06-20

### Added

- **Advanced Telemetry Metrics:** Extended the telemetry pipeline to collect richer user insights. The client now tracks `initialAtsScore`, `atsScoreDelta` (improvement delta), `atsFixesCount` (number of failed rules resolved), `presetSwitches` (history of loaded presets), `themePreference` (active light/dark theme), `undoRedoClicks` (history stack operations), and `markdownRenderTimeMs` (markdown compile performance).
- **Notion Schema Expansion:** Added 7 new properties to the _Jobby Telemetry_ Notion database via the Notion REST API.
- **n8n Workflow Upgrades:** Updated `n8n/jobby-telemetry.json` with mapping configurations for the new telemetry properties and pushed the active workflow to production.

## [1.9.0] - 2026-06-20

### Added

- **User Feedback Pipeline:** Implemented an interactive, premium feedback form modal (triggered from the header action bar) allowing users to rate Jobby (1 to 5 stars), categorize comments (general feedback, feature suggestions, or bug report), and submit details. The modal contains form validation error styling, gold star hover effects, submission spinner loaders, and glassmorphic success checkmarks.
- **Feedback n8n Workflow & Proxy:** Added a `/api/feedback` backend proxy route on the Node server and a new n8n workflow file (`n8n/jobby-feedback.json`) that maps and saves feedback records to the Notion _Jobby Feedback_ database.
- **Telemetry Upgrades:** Upgraded the telemetry subsystem to collect session-wide print counts and keep a list of used buttons, along with browser/OS version and device type details.
- **Broom Icon:** Swapped the "Clear Editor" trash can SVG with a Lucide "broom" icon.

## [1.8.3] - 2026-06-20

### Changed

- **SEO & Semantic HTML Upgrades:** Refactored Jobby to comply with modern SEO and accessibility standards. Wrapped application action buttons in a semantic `<nav>` element, introduced logical heading levels (`h2` landmark headings), associated labels with range sliders and color pickers, and added standard screen-reader-only `.sr-only` styles to unlabeled inputs.
- **Noscript and Crawlable Placeholders:** Added an elegant `<noscript>` fallback screen for clients with JavaScript disabled, and populated `#header-container`, `#editor-container`, `#preview-container`, and `#controls-container` with detailed crawlable fallback descriptions to optimize Jobby for basic web crawlers.
- **Improved Rich Snippets:** Enriched JSON-LD structured data with author, softwareVersion, licensing, and key capabilities metadata.
- **Enhanced Testability:** Assigned unique `id` attributes to modal close actions, external guides, and formatting toolbar buttons to support robust non-regression automated browser testing.

## [1.8.2] - 2026-06-20

### Added

- **Native File System Access Editor Integration:** Replaced the local draft browser storage system with the browser's native File System Access API. Users can now open, save, and "Save As" actual `.md` or `.txt` files directly on their system explorer (with automatic fallbacks for non-supported browsers). This provides a standard desktop editor feel that is much more intuitive for non-power users.
- **Save Dropdown Menu:** Grouped Save, Save As..., and Open options inside a neat, tactile save options dropdown menu next to the "Format" toolbar button, freeing up space in the header actions.
- **Telemetry Pipeline (n8n & Notion):** Added a secure usage and event telemetry pipeline. Editor actions (e.g., session start, file open/save, print, copy, and ATS score changes) are captured by the client and sent to a secure backend proxy route `/api/telemetry`, which asynchronously forwards them to a self-hosted n8n webhook workflow (`n8n/jobby-telemetry.json`) to log insights directly into a Notion database.

### Fixed

- **Printed Floating Menu:** Hid the folded controls dock, floating action buttons, and modal overlays in `@media print` queries to prevent them from showing on the exported PDF.

## [1.8.1] - 2026-06-19

### Added

- **PWA Web App Manifest:** Created standard `manifest.json` under the public directory.
- **Dynamic Manifest Versioning:** Updated the server (`server.js`) to dynamically serve `/manifest.json` and inject the application version from `package.json` at runtime, ensuring `package.json` remains the single source of truth.

### Changed

- **Translucent Controls Dock:** Restyled the vertical preview controls dock to have a modern glassmorphic frosted-glass background in both light and dark themes using `backdrop-filter`. The circular buttons inside the dock are also translucent in the light theme for better aesthetic integration.
- **Improved Dark Mode Readability:** Restyled the Markdown help link `"What is markdown?"` to use a high-contrast bright violet color (`#a78bfa`) in dark mode, solving its previous unreadability against dark slate backgrounds.
- **Polished Folded Layout:** Configured the `.preview-controls` wrapper to hide when folded, removing the empty pill outline caret that appeared on the top right next to the settings cog.
- **Modernized Action Flow (Alert-free):** Removed blocking native `confirm()` popups when loading the Sample, Jobby Updates ("What's New"), clearing the editor, or loading drafts. These actions are now executed instantly.
- **Pre-emptive Undo History States:** Modified overwrite actions to save the current editor state to the history stack _before_ applying the new text, ensuring users can instantly reverse accidental overwrites by pressing `Ctrl+Z` or the Undo toolbar button.

## [1.8.0] - 2026-06-19

### Added

- **Design Panel Hiding & Floating Restore Button:** Integrated a close button (with SVG icon) in the customizer panel's header to collapse the panel and maximize the preview workspace. Added a glassmorphic floating "Design" button at the bottom-right of the window to unfold it. Collapsed/expanded state is persisted in local storage, and the preview canvas dynamically auto-fits its zoom level on state changes. _Special thanks to Maroun Boutanos for the tooltip and design folding suggestions._
- **Markdown Editor Formatting Toolbar:** Integrated an icon-based rich-text formatting toolbar unfolding above the writing canvas, including shortcuts helper tooltips, Undo/Redo, H1, H2, H3, Bold, Italic, Link, Lists, Accent/Muted styling, and Section Move Up/Down.
- **Custom History Stack (Undo/Redo):** Implemented client-side history state tracking to support local undo and redo actions in the editor, bound both to visual toolbar buttons and hotkeys (`Ctrl+Z`, `Ctrl+Y`, `Ctrl+Shift+Z`).
- **AI Wording & Prompting Reminders:** Added dedicated subsections in the About Modal and Help Documentation educating users on using Markdown with AI tools, highlighting that they should tailor their resumes with AI and explicitly prompt it with `"generate in MD format"` for clean, copy-paste compatibility.

## [1.7.0] - 2026-06-16

### Added

- **Save/Load Local Markdown Drafts:** Introduced "Save" and "Load" buttons in the editor actions toolbar to allow users to bank a local copy of their Markdown to `localStorage` and load it at any time with a confirmation prompt.
- **Why Markdown (Why MD) Info:** Added an educational section to the "About" modal detailing the benefits of Markdown (e.g. content-formatting separation, ATS compliance, portable, and easily readable by machines).
- **All Preset Buttons Renameable:** Expanded the double-click rename functionality to _all_ built-in color presets (B&W, Dark, Corporate Blue, Soft Blue, Soft Green, Soft Red, Custom, and Funky). Custom names are persisted locally.
- **Import/Export Design Configurations:** Added JSON export and import options in the Developer Tools modal, permitting developers to download their styling settings or upload existing JSON styles to apply them instantly.
- **Enhanced Print Margins & Page Size Sync:** Rewrote print layout margin management to set browser `@page { margin: 0; }` and dynamically translate margins into `.a4-sheet` paddings. This avoids white margin borders on color themes/sidebars. Synchronized `@page` size to Letter or A4 based on the preview's format choice.
- **Visual Polishing:** Reordered custom slots (`Custom`, `Funky (please edit yours)`), removed the redundant manual "Update" button, repositioned the page format selector directly next to the zoom indicator in the preview header, and replaced the "Clear Editor" icon with a standard trash-can SVG.

## [1.6.5] - 2026-06-16

### Added

- **Help Modal & Detailed Markdown Documentation:** Added a dedicated Help modal accessible via a link in the About dialog. It fully explains standard Markdown formatting, layout split rules, custom Jobby tags, and links to Markdown best practices.
- **3 Renameable Design Preset Slots:** Replaced the single custom slot with Custom 1, Custom 2, and Custom 3 presets arranged in a 3x2 grid. Supports click-to-load/save, auto-save synchronization, and double-click to rename with strict input validation (character allowlist, length limit, XSS tag stripping).
- **SPA Client-Side Routing:** Configured Node server and frontend loader to support direct routing for `/sample` and `/whatsnew` to load template documents automatically without prompt warnings.
- **Header & Editor Layout Polishing:** Simplified editor header actions (Copy/Clear) to be icon-only. Configured CSS Container Queries on `.editor-panel` to hide button text and toggle labels dynamically when the panel is narrow.
- **Editor Navigation Cursor Echo:** Added cursor tracking to trigger the flashing cursor radar echo immediately on ArrowUp/Down/Left/Right navigations (keydown/keyup).
- **Logo Roll Easter Egg:** Embedded a 360-degree rotation animation when clicking the Jobby logo icon in the main header, About modal, or Help modal.

---

## [1.6.0] - 2026-06-16

### Added

- **Markdown Editor Syntax Highlighting:** Interactive syntax coloring (headers, lists, bold, italic, links, code blocks, and blockquotes) custom-designed for Dark and Light (Paper Cream) themes.
- **Syntax Highlighting Toggle:** "Syntax Color" switch in the editor's header to enable or disable the overlay.
- **Keyboard Shortcuts:**
  - `Ctrl + B` for Bold
  - `Ctrl + I` for Italic
  - `Ctrl + K` for Link (with prompting for URL)
  - `Ctrl + 1` / `2` / `3` for H1 / H2 / H3 headers
  - `Ctrl + UpArrow` / `DownArrow` to move lines or **entire sections** structurally.
- **Interactive Guide:** Floating keyboard shortcuts legend/tooltip helper `ⓘ Shortcuts` inside the editor header.
- **Layout Button groups:** Sleek pill-style toggle button groups replacing traditional layout dropdown selects.
- **Expert Mode (Advanced Mode):** Added an Expert Mode toggle switch at the top of the controls panel with a popover help menu detailing the unlocked settings. Unlocks advanced color pickers, section spacing, dynamic column splits, alternate fonts, and n8n webhook sync.
- **Dynamic Column Split Slider:** A modern, slick visual percentage split slider allowing real-time column resizing. Styled with a vertical divider bar handle fitting the widget height (46px) to cover gaps and vertical dividers, 1-to-1 mouse drag tracking (no parallax), and automatic value inversion when swapping Sidebar Position (Left <> Right) to keep the split aligned.
- **Column Cosmetic Options:** Redesigned options into aligned, card-styled `.cosmetic-group` collapsible detail containers. Added a **Shadow Color** picker with CSS `color-mix` soft 15% opacity support, alongside distance, border width/opacity, and gradient controls.
- **Column Layout Alignment:** Fixed CSS Grid auto-placement wrapping in `2-column` mode by forcing both main and sidebar columns to stay in `grid-row: 1` to guarantee perfect vertical alignment.
- **Optimized Typing Performance:** Decoupled syntax highlighting from preview compilation. Syntax highlighting updates synchronously on keystrokes for instant visual feedback, while the heavy preview layout rendering and saving are debounced by 200ms to eliminate all typing lag.
- **Column Font Preferences:** Options to adjust the column font size (smaller/standard) and apply a clean alternative sans-serif font family, grouped side-by-side in a compact row.
- **Blockquote Editor Highlighting:** Added support for blockquote `> text` syntax highlighting in the editor with a bold colored `>` symbol and italicized quote body.
- **Colors before Layout:** Reordered sections in the Customizer panel to present color palettes before structural settings.
- **Centralized Versioning:** Read and inject `version` from `package.json` dynamically into static resource imports cache-busting, header about badge, API endpoints, and Makefile.
- **Client JS Modularization:** Refactored monolithic `app.js` into modular ES modules (`syntax.js`, `developer.js`, `exports.js`, `theme.js`, `zoom.js`, `print.js`) under `public/js/`.
- **Developer Auth Modal:** Replaced old browser `window.prompt()` authorization with a beautifully integrated inline modal form styled with existing modal components.
- **Workflow Versioning Support:** Updated n8n PDF rendering nodes to support dynamic daily document increments and optional resume version footer or sidebar displays based on `config.showVersion`.
- **Automated Publish Info Injection:** Enhanced n8n sync script to automatically inject current timestamps and git commit hashes as root level comments and visual sticky notes (`Last Publish Info`) onto the workflow canvases.

---

## [1.5.0] - 2026-06-11

### Fixed

- Updated Google Tag ID regex validation inside `public/index.html` to support `GT-` prefixes.
- Docker compose execution fixes in `Makefile` passing `--env-file` flags.
- Makefile shortcut targets (`prod-up`, `prod-down`, `dev-up`, `dev-down`) and compatibility aliases.
- Introduction of [doppler](https://www.doppler.com/) for secrets management.

---

## [1.4.0] - 2026-06-11

### Changed

- **Docker Infrastructure Reorganization:** Consolidated Dev and Prod docker files inside parent `docker/` folder and setup `.env.dev` / `.env.prod` environment structures.
- **n8n Core Upgrade:** Upgraded n8n containers to `v2.25.2` with full support for AI nodes and MCP servers.
- **Vector Logging:** Configured local Vector agent for secure, project-segregated log shipping to Axiom.

---

## [1.3.0] - 2026-06-11

### Changed

- **Web App Modularization:** Split raw `index.html` into component bricks (`header.html`, `editor.html`, `preview.html`, `controls.html`, `about-modal.html`) loaded dynamically on start.
- **Developer Tools Security:** Added developer authentication token stored inside local storage to restrict developer panel access.

---

## [1.0.0] - 2026-06-11

### Added

- Initial release of Jobby ATS resume markdown editor with side-by-side live A4 sheet preview, bidirectional cursor sync mapping, local storage auto-save, and pdf printing support.

---

## 🔗 Jobby Project Links

- **[README](README.md)** - Project overview, architecture, directives and guide.
- **[Installation Guide](INSTALL.md)** - Learn how to set up Jobby locally or via Docker.
- **[Security Policy](SECURITY.md)** - View our security policy and vulnerability reporting instructions.
- **[License](LICENSE)** - View the MIT License terms.
