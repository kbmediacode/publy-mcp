<p align="center">
  <img src="assets/logo.png" alt="publy.ch" width="280">
</p>

# publy.ch MCP Server

Connect ChatGPT, Claude, Cursor or Claude Code to your [publy.ch](https://publy.ch) workspace. Your assistant can see what needs attention today, read reviews, comments and metrics, draft posts and replies in your business's voice, and schedule them once you approve.

publy.ch is a social media and visibility tool for Swiss businesses. It brings social media scheduling, Google reviews, blog, form inquiries and AI visibility together in one place.

**Note:** This repository contains no source code. The server is hosted and operated by publy.ch. This repository documents it.

## At a glance

| | |
|---|---|
| Type | Hosted remote MCP server, nothing to install |
| Transport | Streamable HTTP, stateless |
| Endpoint | `https://auth.publy.ch/functions/v1/mcp`. You choose the workspace when signing in. |
| Auth | OAuth 2.1 with PKCE (ChatGPT, Claude) or an access key as bearer token (Cursor, Claude Code) |
| Protocol versions | `2025-11-25`, `2025-06-18`, `2025-03-26` |
| Tools | 25, see [docs/werkzeuge.md](docs/werkzeuge.md) and [tools.json](tools.json) |
| MCP Apps | In-chat photo upload window (`ui://publy/fotos-hochladen`) |
| Requirement | Workspace on the **Local** or **publy Premium** plan |
| Language | German. Tool names and descriptions are in German. |

## What the assistant can do

- **Read:** today's open items, metrics, Google reviews, comments, published posts, form inquiries, gallery, verified business facts, AI visibility and blog drafts
- **Upload photos in chat:** in Claude, a window opens where you drop your photos and the assistant schedules them
- **Accept finished images:** images created by the assistant or an image tool go into the gallery and can be scheduled with a post
- **Draft:** suggest post texts and replies, create draft posts, edit or reject blog drafts, propose business facts
- **Publish** (only with this permission): schedule posts, including a whole month at once, send replies and approve blog drafts. The assistant asks for explicit approval first.

Channels: Instagram, Facebook, LinkedIn, X (Twitter), TikTok, YouTube, Pinterest and Threads, depending on what the workspace has connected.

It **cannot** connect or disconnect channels, change plan, billing or access, or delete anything. publy.ch does not generate images through this connection.

## Connect

1. Add a custom connector or MCP server in your assistant with this address:
   ```
   https://auth.publy.ch/functions/v1/mcp
   ```
2. Sign in with your publy.ch account.
3. Choose the workspace and permissions, then allow access.

Each connection is bound to one workspace. To connect a second workspace in the same assistant, use that workspace's own address from **Einrichtung → MCP** (`https://auth.publy.ch/functions/v1/mcp/<id>`).

Step-by-step instructions for each assistant (in German) are in [docs/verbinden.md](docs/verbinden.md).

## Permissions

| Permission | Allows |
|---|---|
| **Lesen** (read) | View metrics, reviews, comments, posts, blog, inquiries, AI visibility and gallery. Always included. |
| **Entwerfen** (draft) | Suggest texts and replies, create drafts, edit blog drafts. Nothing becomes public. |
| **Veröffentlichen** (publish) | Schedule posts, send replies, approve blog drafts. The assistant asks first. |

Tools outside the granted permissions are not listed to the assistant.

## Cost

The connection itself is included in the plan. Two tools use one action each from the workspace's monthly quota because a language model writes the text: `beitragstext_vorschlagen` and `antwort_vorschlagen`. Everything else is free.

## Security and data

Each connection is bound to exactly one workspace and can be revoked in publy.ch at any time. Every call is logged. **Whatever the assistant reads is sent to its provider** (e.g. OpenAI or Anthropic), including names from reviews and inquiries. Details (German): [docs/sicherheit-und-daten.md](docs/sicherheit-und-daten.md).

## Links

- Website: https://publy.ch
- Privacy policy: https://publy.ch/datenschutz
- Terms: https://publy.ch/agb
- Legal notice: https://publy.ch/impressum
- Contact: hallo@publy.ch

## Provider

KBX GmbH, Im Feld 9, 6212 St. Erhard, Switzerland
