---
name: technical-docs
description: Writes and reviews technical documentation that a reader can act on. Use when writing or editing a README, guide, tutorial, reference, design doc, ADR, runbook or docs page, and when reviewing documentation or deciding where a piece of it belongs.
---

# Technical docs

A document is a cost: to write, to read and to keep true. It pays for itself when a **reader** gets something done or understood faster than they could without it. Every choice below serves that reader, not the writer or the system being described.

## Writing or changing a document

### 1. Name the reader and the job

Write down, before drafting:

- **Reader**: their role, and what they already know about this subject. A teammate who built it and a newcomer from another team need different documents.
- **Job**: what the reader can do or decide after reading. Phrase it as an outcome: "deploy a preview build", "choose between the two queue designs".
- **Scope**: what the document covers, and what the reader might expect it to cover but it does not. Link to where that lives.

If the reader or the job is unclear, ask the user. When nobody can be asked, choose the likeliest reader and state that choice in your report. A document for no one in particular serves no one.

If the job cannot be done as asked, such as a goal the system does not support, say so at the top of the document and scope it to what is true.

### 2. Pick one type

Ask two questions of the content: does it direct **action** or describe **what is**? Does it serve the reader's **study** or their **work**?

| Content | Serves | Type |
|---|---|---|
| Directs action | Study | Tutorial: a lesson that builds skill |
| Directs action | Work | How-to guide: steps to one real goal |
| Describes what is | Work | Reference: facts to look up |
| Describes what is | Study | Explanation: the why and the context |

Decisions get their own type: a design doc proposes one, an ADR records one. A README is the front door: it says what the project is, gets the reader to a first result, and routes everything else to its home.

Keep each document to one type. When content of another type creeps in, give it its own page and link to it. Read [types.md](types.md) for the shape of each type.

### 3. Draft

- **Lead with the answer.** The first paragraph says what this is and what the reader gets, so a reader who stops there still leaves with the point.
- **Headings name what the section holds**, with the keyword first, so a reader can skim to it.
- **One idea per sentence, one topic per paragraph.** A sentence holding a list becomes a list.
- **Show, then tell.** A working example beats a paragraph about one.
- **One home per fact.** Link to where a fact already lives, rather than restating it.
- **Every fact has a source**: the code, a command you ran, or the user. When a fact the reader needs has none, ask, or leave a visible `TODO:` naming the open question. This includes small details: a number, a path, a command or how to connect. A plausible guess in a document reads as truth.

Read [style.md](style.md) before polishing sentences, procedures or code samples.

### 4. Prove it works

- Run every command and code sample against the current system, exactly as written.
- Check every link resolves.
- **Reader test**: give the document, with no other context, to someone or a subagent matching the reader, and have them do the job. Every question they ask or step they guess at is a gap to fix.

Done when the reader test completes the job without guessing, and every sample has run. When you cannot run something, the document is not done: list what is unverified in your report.

## Reviewing a document

Check it against the four steps: is the reader and job clear, is it one type, does it lead with the answer, and does it still match the system? Report each problem with the line, what it costs the reader, and a fix. Start with wrong facts: a wrong document is worse than a missing one.

## Keeping documents true

- Keep docs next to the code they describe, in the place and naming the project already uses, and change them in the same commit as the behavior.
- Prefer facts that do not go stale: generated reference, version-free wording, a link instead of a copy.
- Delete a document nobody needs rather than leaving it to drift.

## Reporting

Keep it to a line or two: who the document is for, what job it does, what was verified, and what is still open.
