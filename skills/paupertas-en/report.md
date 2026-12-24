# Stage report in HTML (`html_report: yes`)

In long work or a big project, when closing a stage or a round of agents, deliver
`paupertas/report-<stage>.html`: a single file, with no external dependency.

## Content

- What was done, first as images: screenshots, before and after, charts, a timeline. What was verified and
  what was not; links to the previews.
- The pending questions, numbered, each with its recommendation and what changes depending on the answer.
- In the conversation, only 2 or 3 summary lines, the link and the short questions, without repeating the
  report.

## Who builds it (the HTML does not go through the main conversation)

HTML written here would stay in the context and be reread at every following step. So:

1. Write only the data to `paupertas/report-<stage>.json`: facts, numbers, screenshot paths and questions
   with recommendations. It is what you would have to think through anyway.
2. If the project already has the report script (see `mapa.md`), run it with the data file.
3. Otherwise, an agent builds the HTML from the data: Haiku for a simple report, Sonnet if it has charts or
   a more careful layout. It returns only the file path.
4. On the project's second report, propose creating the script: a Sonnet agent makes the template and the
   generator once, and from then on building it costs no model tokens and the look is always the same.

A report of a few lines needs no agent and no HTML: it goes straight into the conversation.

## Afterwards

Record the HTML and the JSON in `temporarios.md` with the condition "answered and seen". When the user
answers everything and says they saw it, delete both and remove the lines.
