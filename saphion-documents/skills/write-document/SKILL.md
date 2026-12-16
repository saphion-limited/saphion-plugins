---
name: "write-document"
description: "Write or edit the content of a Document in Saphion when the person names no file format. Give the whole content when you have it. For longer work, start with the outline before any search."
user-invocable: false
metadata:
  outcome: "A document that lives in Saphion, written or changed: outlined first, filled one section at a time, edited in place without overwriting the person's own changes, and answered in its comment threads."
  not-outcomes: |-
    A blank Document for the person to fill in. Create it with the title alone.
    Answer in the conversation without making a document.
    Make a spreadsheet, a presentation or an app.
  hand-over-make-document: "A Word or PDF file named, tracked changes wanted, or a .docx to change or use as a template: the make-document skill builds the file. Needing to send, attach or print a document is no reason to pick Word."
---
# Write a Saphion document

For a document that lives in Saphion beside the chat, something the person will keep, share or return to; a short answer belongs in the chat. Its `title` is the Document's name and is required; the owner and dates under it are drawn by the app, so never write them or the title into the body.

When you already have the content (a short document, or one the person dictated), make it in one call: `document_change` with act `create_page` and the whole content as `markdown`, in the blocks the tool lists. When the content needs research or is long, the first call of the turn is `document_change` with act `create_page` with an `outline`, alone, before any search or planning: it opens the document at once. Then fill one section per call.

`guide document` (`guide document.editing`, `guide document.comments` and `guide document.diagram` are its other topics) holds what the tool's list does not: images, widgets, mentions and links, dates, dropdowns, colours, diagrams and the craft of which block fits which content. Read it before using one of those.