<p align="center">
  <img src="assets/logo.png" alt="publy.ch" width="280">
</p>

# publy.ch MCP Server

Connect ChatGPT, Claude, Cursor or Claude Code to your [publy.ch](https://publy.ch) workspace. Your assistant can see what needs attention today, read reviews, comments and metrics, draft posts and replies in your business's voice, and schedule them once you approve. It also manages your whole Google Business Profile: opening hours, holidays, description, categories, photos, services, attributes, service area and Google posts.

**publy.ch is a social media tool for Swiss businesses.** Its core is creating, designing and scheduling posts for Instagram, Facebook, LinkedIn, X, TikTok, YouTube, Pinterest and Threads. On top of that come comments, Google reviews, QR codes and posters, forms, blog and AI visibility. The full product scope, and which parts are available via MCP, is in [docs/what-publy-does.md](docs/what-publy-does.md).

**Note:** This repository contains no source code. The server is hosted and operated by publy.ch. This repository documents it.

## At a glance

| | |
|---|---|
| Type | Hosted remote MCP server, nothing to install |
| Transport | Streamable HTTP, stateless |
| Endpoint | `https://auth.publy.ch/functions/v1/mcp`. You choose the workspace when signing in. |
| Auth | OAuth 2.1 with PKCE (ChatGPT, Claude) or an access key as bearer token (Cursor, Claude Code) |
| Protocol versions | `2025-11-25`, `2025-06-18`, `2025-03-26` |
| Tools | 113, 27 of them for the Google Business Profile, see [docs/werkzeuge.md](docs/werkzeuge.md) and [tools.json](tools.json) |
| Guide | [publy.ch/docs/mcp/en/](https://publy.ch/docs/mcp/en/), for agents also as Markdown: [publy.ch/docs/mcp/en.md](https://publy.ch/docs/mcp/en.md) |
| MCP Apps | In-chat photo upload window (`ui://publy/fotos-hochladen`) |
| Requirement | Workspace on the **Local** or **publy Premium** plan |
| Language | German. Tool names and descriptions are in German. |

## What the assistant can do

- **Social media:** write captions in the business's voice, create drafts with images or a video, schedule posts on up to eight channels, a whole month at once, reschedule, edit and delete scheduled posts, read published posts and their metrics
- **AI visibility:** read how often ChatGPT, Perplexity, Gemini and Claude mention the business, add and remove measured questions, set the number of blog posts per month and the approval mode, plus the blog's target, look and whether it runs, including the blog under /blog on the website publy.ch hosts. Plus the two hosted websites (one with blog, one without): upload, switch online or offline, connect a domain
- **Google Business Profile:** read and edit the whole profile: description, phone, website, categories, opening hours, holidays and more hours such as delivery, service area, opening date, photos, attributes, services, food menu and action links such as "Book". Schedule Google posts (update, event, offer), read the profile check with its score and the search keywords, edit review replies and configure automatic replies
- **QR codes and forms:** create tracked QR codes, change their target and read their scans; create forms (also from templates), edit texts and fields, publish them and manage their submissions
- **Replies, brand and on site:** maintain reply snippets and the sign-off line, configure the review widget, maintain the brand and the business facts including the review list and writing style, create job sites and suggest on-site post texts
- **Read:** today's open items, metrics, Google reviews, comments, scheduled and published posts, form inquiries, gallery, verified business facts, AI visibility and blog drafts
- **Upload photos in chat:** in Claude, a window opens where you drop your photos and the assistant schedules them
- **Accept finished images and videos:** images and videos (MP4 or MOV) made by the assistant, an image or video tool or yourself can be scheduled with a post, including Instagram Reels, TikTok and YouTube
- **Draft:** suggest post texts and replies, create draft posts, edit or reject blog drafts, propose business facts
- **Publish** (only with this permission): schedule posts, including a whole month at once, reschedule, edit and delete scheduled posts, send replies, approve blog drafts, steer the blog and change the Google profile. The assistant asks for explicit approval first.

Channels: Instagram, Facebook, LinkedIn, X (Twitter), TikTok, YouTube, Pinterest and Threads, depending on what the workspace has connected.

This MCP access **cannot** design posters or templates or draw the image of a QR code (the server returns the code's short link), connect or disconnect channels or the Google profile, change plan, billing or access, delete social media posts that are already published, delete Google reviews (only Google can), or change the business type or mark the profile permanently closed. publy.ch does not generate images or videos through this connection. These limits apply to the MCP access only; the app does all of this, see [docs/what-publy-does.md](docs/what-publy-does.md).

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
| **Lesen** (read) | View metrics, reviews, Google profile, comments, posts, blog, inquiries, AI visibility and gallery. Always included. |
| **Entwerfen** (draft) | Suggest texts and replies, create drafts, edit blog drafts. Nothing becomes public. |
| **Veröffentlichen** (publish) | Schedule posts, send replies, approve blog drafts, change the Google profile. The assistant asks first. |

Tools outside the granted permissions are not listed to the assistant.

## Cost

The connection itself is included in the plan. Two tools use 0.1 credit each from the workspace's monthly credit balance because a language model writes the text: `beitragstext_vorschlagen` and `antwort_vorschlagen`. Everything else is free, including all Google profile tools.

## Security and data

Each connection is bound to exactly one workspace and can be revoked in publy.ch at any time. Every call is logged. **Whatever the assistant reads is sent to its provider** (e.g. OpenAI or Anthropic), including names from reviews and inquiries. Details (German): [docs/sicherheit-und-daten.md](docs/sicherheit-und-daten.md).

## Links

- Website: https://publy.ch
- Privacy policy: https://publy.ch/datenschutz
- Terms: https://publy.ch/agb
- Legal notice: https://publy.ch/impressum
- Contact: team@publy.ch

## Provider

KBX GmbH, Im Feld 9, 6212 St. Erhard, Switzerland
