# UniWork connector

Connects an AI assistant to [UniWork](https://uniworkos.com), where a team keeps its tasks, projects, meetings and documents. Ask about your work and hand work over without leaving the assistant.

This repository holds only the connection settings: the server runs at `https://uniworkos.com/mcp`, and there is nothing to install or run yourself.

## What you can ask

- "What do I have to do this week in UniWork?"
- "Find our launch plan in UniWork and summarize it."
- "Create a UniWork task for Lan to prepare the demo, due Friday, high priority."
- "Save these notes as a page in my UniWork folder."

## Before you connect

You need a UniWork account that belongs to an organization, and an owner or admin of that organization must allow AI assistants: Settings › Mind › Outside assistants › Connect and read.

## Connect

**Grok Build (formerly Cursor).** Install the UniWork plugin from the Marketplace, or add the server to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "uniwork": { "url": "https://uniworkos.com/mcp" }
  }
}
```

**Claude Code**

```bash
claude mcp add --transport http uniwork https://uniworkos.com/mcp
```

**Any other assistant that supports MCP.** Add a remote server with the address `https://uniworkos.com/mcp` and sign in with OAuth. Steps for Claude, ChatGPT, Perplexity and Mistral are in the [guide](https://uniworkos.com/docs/ai-assistants).

Your browser then opens UniWork's permission screen. The assistant can only read unless you turn on **Allow create and edit** there. No API key or other setting is needed.

## What it can and cannot do

- It works on your behalf and sees only what you can see in UniWork.
- It can create and update tasks and projects, schedule meetings, and save pages and files, if you and your organization allow it.
- It cannot delete anything, and it does not read UniWork chat or email.
- Every change is recorded in UniWork with your name and the app's name.
- Disconnect at any time in UniWork: Settings › Connections.

## Support and security

Email contact@unicomhub.com. To report a vulnerability, put "Security" in the subject and include the steps to reproduce it; please do not open a public issue. [Privacy policy](https://uniworkos.com/privacy) · [Terms](https://uniworkos.com/terms)

## License

The files in this repository are under the [MIT License](LICENSE). The UniWork service, name and logo are not.
