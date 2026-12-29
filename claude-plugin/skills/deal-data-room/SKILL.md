---
name: deal-data-room
description: Set up and follow a virtual data room in HelpRange for selling a company, fundraising, due diligence or a property sale. Use when the user wants a data room with folders and an NDA, wants to invite buyers or investors, or asks which guests read which documents.
---

# Data room for a deal

Needs the HelpRange MCP server (`https://www.helprange.com/mcp`). If its tools are missing, tell the user how to connect it and stop. Data rooms need a paid plan or the trial; `get_plan` shows what the team has.

## Set up

1. Ask only for what is missing: the kind of deal, the room's name and whether guests accept an NDA first.
2. Call `create_deal_room`. It makes the folders and settings and sends no invitations.
3. Add documents already in HelpRange with `add_room_documents`. For new files use `create_upload_link`.
4. Show the user the room link and the list of folders, and let them check the room.

## Invite

`invite_room_guest` can send an e-mail at once. Before calling it, show the exact addresses and get a clear yes. Repeat every line of `warnings` from the answer.

## Follow

- `list_room_views`: which guest read which document and for how long.
- `list_room_questions`: open questions in the room's Q&A.
- `list_access_requests`: people waiting to be let in.

Start with what needs an answer today, then who is most active. Reading time is a sign of interest, not proof of a decision.

## Ask first

Get a clear yes before `remove_room_guest`, `remove_room_documents`, `update_data_room` or `set_room_guest_access`: guests notice these changes at once.
