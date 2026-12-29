---
name: share-and-track
description: Share a document (pitch deck, proposal, contract, report) as a protected, tracked HelpRange link and report who opened it and which pages they read. Use when the user wants to send a file securely, protect a PDF with a watermark or expiry date, or asks who read a document they shared.
---

# Share a document and see who reads it

Needs the HelpRange MCP server (`https://www.helprange.com/mcp`). If its tools are missing, tell the user how to connect it and stop.

## Share

1. Find the document.
   - Already in HelpRange: `search` with words from its name. If several match, ask which one.
   - Not in HelpRange yet: call `create_upload_link`, give the user the page address and wait until they say the file is there. The address works once, for 30 minutes.
2. Call `share_file_securely` with the document. Defaults: the reader types an e-mail address first and sees it as a watermark on every page.
   - Set `recipient` when the link is for one person, so the views can be told apart. One link per person works best.
   - Set `expires_on` when the user names a date.
3. Give the user the link and the protection line from the answer, word for word. If a protection was left out because of the plan, say so.

Do not send the link to anybody yourself unless the user asks for it.

## Report

- One document: `get_document_stats`.
- One link: `list_link_views`.
- Everything recent: `list_recent_views`.

Lead with what the user can act on: who opened it, when, the pages they spent the most time on and whether they came back. Give times as the tool returns them. An anonymous view stays anonymous: never guess who it was.

## Limits to be honest about

A watermark and view-only access make copying harder and easier to trace. They cannot stop a photo of the screen. Do not promise more than that.
