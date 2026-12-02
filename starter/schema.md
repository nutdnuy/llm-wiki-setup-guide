# Vault Schema

## File roles

| Path | Role |
| --- | --- |
| `raw/` | Original source material and source records |
| `drafts/` | Proposed wiki pages or revisions |
| `wiki/` | Pages reviewed and accepted by the user |
| `templates/` | Starting formats; replace placeholders before using |
| `index.md` | Links and one-line summaries for source and wiki pages |
| `log.md` | Chronological record of accepted changes |

## Names and dates

Use lowercase filenames with hyphens, such as `retrieval-evaluation.md`. Use descriptive names and ISO dates (`YYYY-MM-DD`). Include a date in a source filename when retaining multiple versions. Avoid renaming existing sources without explicitly updating their citations.

## Metadata

Source notes require `title`, `type: source`, `status: captured`, `captured`, and `origin`. Use `unknown` when the author or publication date cannot be determined. Describe whether the text is complete, an excerpt, or a summary in the body.

Concept pages require `title`, `type: concept`, `status`, `created`, `updated`, and `tags`. Status is `draft` in `drafts/` and `reviewed` in `wiki/`. The example page is explicitly marked `example` and is not real evidence.

Index, schema, instructions, log, and folder README files are navigation/configuration documents and do not need concept front matter.

## Citation rules

Use ordinary relative Markdown links, for example `[Source](../raw/example-source.md)`, and identify the supporting section or page in the sentence. Link to the original URL in the source record when available. Do not treat a URL alone as proof that its contents were read.

Every substantive factual claim in a wiki page should have a traceable source. Label inferences and recommendations separately. If evidence is missing, keep the statement as an open question.

Wiki links in `index.md` start from the vault root. Links in `wiki/` and `drafts/` start from their own folder. Recheck paths after moving a note.

## Review and logs

Draft first, review with the user, then promote to `wiki/`. For an existing topic, propose an update to that page rather than creating a near-duplicate. A log entry includes the date, action, affected pages, and a short explanation. Record who reviewed a change only when known.

## Templates

The placeholders in the template files are plain text. There is no template plugin or automatic date replacement configured in this starter. Replace them manually or ask your agent to fill them using known information.
