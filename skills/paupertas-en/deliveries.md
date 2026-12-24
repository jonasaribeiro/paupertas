# Deliveries: previews, manual tests and lists

## Preview link (`preview_link: yes`)

- Every preview, image, video, document or generated page comes with a clickable link to the file itself,
  one per item, with a name that says what it is. Never just the folder name, and without waiting to be
  asked.
- Format: `[name](path)`, with the path relative to the folder where the session was opened when the file is
  in it; outside it, the absolute path. Keep the preview somewhere that does not vanish, so the link still works later.
- Interactive page: if there is a tool to publish a private page and the content is not sensitive, give
  the published link, which opens ready to use. Otherwise, a link to the file.
- Several previews: a short list, one line per item, to open in any order. A new version of the same item
  comes with the new link and says what changed.
- Do not open it yourself unless the user asks. This also applies to what agents generated.

## Stage report in HTML (`html_report: yes`)

In long work or a big project, when closing a stage or a round of agents, generate
`paupertas/report-<stage>.html`: a single file, with no external dependency, simple.

- What was done, shown first as images: screenshots, before and after, charts, a timeline; what was verified and
  what was not; links to the previews.
- The pending questions, numbered, each with its recommendation and what changes depending on the answer.
- In the conversation, only 2 or 3 summary lines, the link and the short questions, without repeating the
  report.
- Record it in `temporarios.md` with the condition "answered and seen". When the user answers everything
  and says they saw it, delete it and remove the line.

## Visual work (`visual_preview: yes`)

- Before doing the full version, show a cheap preview with 2 or 3 options and your recommendation. First
  read the identity and references the project already has.
- A small adjustment to an approved visual needs no options.
- A visual correction that applies to the rest becomes one line in the project's guidelines, if it has any.
- **In the product, show instead of describing:** when creating or changing a screen, each important piece
  of information gets an element understood without reading — a bar or icon instead of a bare number, a
  color that changes with the state, an arrow or glow on what can be used, a chart instead of a table. If
  only text explains it, the visual is missing. Follow the design the project already has; what would
  change its look becomes a proposal.

## Manual test

When the user is going to test, hand over what to do, the expected result and the test command or data
ready to copy, complete, on one line, saying where to run it. What you can run yourself, run.

## List of the user's items (`checked_list: yes`)

Notes, corrections or requests in a list: write the items in `estado.md` before starting. At the end,
return all of them, one per line: done, how to test; or not done, why. An item leaves the list only when
the user confirms it or says to remove it.

"Note it for later" is only noting it in `paupertas/depois.md` (later): without starting the work and
without a commit.
