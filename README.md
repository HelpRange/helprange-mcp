# HelpRange for AI assistants

Share a document as a tracked link, set up a data room and ask who read which page, from Claude, Gemini CLI, Cursor or any other assistant that speaks MCP.

[HelpRange](https://www.helprange.com/mcp-server?utm_source=github&utm_medium=repo&utm_campaign=helprange-mcp) is a secure document sharing and virtual data room service. This repository holds two skills and the settings for its remote MCP server. There is nothing to run on your computer.

## What you can ask

- "Share our pitch deck with Anna, watermark it and let the link end on 31 January."
- "Who opened the proposal this week, and which pages did they read?"
- "Set up a data room for selling my company, with an NDA before access."
- "Which buyers have open questions in the data room?"

## Install

**Claude Code** (server and skills)

```
/plugin install helprange --marketplace HelpRange/helprange-mcp
```

Only the server: `claude mcp add --transport http helprange https://www.helprange.com/mcp`

**Skills** (Claude Code, Cursor, Codex and others)

```sh
npx skills add HelpRange/helprange-mcp
```

**Gemini CLI** (server and skills)

```sh
gemini extensions install https://github.com/HelpRange/helprange-mcp
```

**Cursor and other MCP clients**

```json
{
  "mcpServers": {
    "helprange": { "url": "https://www.helprange.com/mcp" }
  }
}
```

The first time, your browser opens HelpRange: sign in and allow access. For servers without a browser, use a team API key instead ([developer pages](https://www.helprange.com/developers)).

## What is inside

| Path | What it does |
|---|---|
| `skills/share-and-track` | Shares a document with a watermark or an end date, then reports who read it |
| `skills/deal-data-room` | Sets up a data room, invites the guests you name, follows their questions |
| `.mcp.json`, `gemini-extension.json` | Connection to `https://www.helprange.com/mcp` |

## Access and data

The assistant works with the rights of the person who signed in and sees only that account. What it reads goes to the AI provider you use, so check their terms before you ask about confidential documents. You can disconnect it at any time in HelpRange under Integrations.

Some tools act at once. Inviting a guest, sending a document for e-signature, reminding signers and cancelling a signature request can send e-mails right away, and adding documents to a data room can notify its guests. The skills tell the assistant to ask you before it invites guests, removes something or changes a room, but the server itself does not wait for a second confirmation. Keep your client's approval prompts on for tools marked destructive.

Works on every plan. Free covers documents and share links within its limits; data rooms and the other tools need the trial, a Deal Room Pass or a paid plan ([prices](https://www.helprange.com/pricing)).

## Help

hello@helprange.com or an issue in this repository. The skills and settings are under the [MIT licence](LICENSE); the HelpRange service has its own [terms](https://www.helprange.com/terms).
