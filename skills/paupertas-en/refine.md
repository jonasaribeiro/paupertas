# Refining the idea before starting a project

**When to offer** (`refine`): a new project (empty folder, or the user describes something about to
start) that will take more than a day. Ask once: "Want to refine the idea before starting? It's rounds of
questions, and a critic looks for where each choice could go wrong." Also when the user asks ("refine
this idea", `/paupertas refine`). On a small task, do not offer.

## Rounds

- Build the decision tree: each decision opens the ones that depend on it. A round carries every
  decision whose prerequisites are already answered, numbered, each with your recommendation. One that
  depends on another still open waits for the next round.
- Facts (code, files, web, connectors) you look up; only decisions belong to the user. No answer means the
  recommendation; if it conflicts with another answer in the same round, point out the conflict.
- Each question stands on its own: a new term explained in a few words, with an example.
- Each settled decision goes right away into `paupertas/decisoes.md` (decision, why, what was discarded).

## The critic

After each answered round, a background agent (`model` sonnet; opus if the decision involves money,
security or architecture that is hard to undo). It receives only `paupertas/decisoes.md` and the round's
answers, not the conversation. The request:

> For each answer, imagine that six months from now the project failed because of it. Give the most
> likely reason, the sign that it is happening and an alternative. At most three points, only the ones
> that would change the decision; if nothing is serious, say "nothing serious". Do not repeat a point
> already answered in the file.

While it runs, do the fact lookups for the next round. Each critic point goes into the next round as a
question ("The critic sees a risk in X because Y. Keep it, or switch to Z?"), with your recommendation.
A decision that is only aesthetic or easy to undo does not go through the critic.

## End

It ends when no decision is left open. Show the result on one screen: the tree or a table with the
decisions, and the risks accepted. No code before the user confirms. Then propose `/clear`: the next
session starts from `decisoes.md`, with a small context.

Idea adapted from Matt Pocock's grill-me (MIT license).
