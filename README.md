# Connect WhatsApp to AI: ChatGPT, Claude, Grok, Gemini, Muse

How to connect the WhatsApp number you already use to an AI assistant, so it can read, search and (with some services) send your messages. No code, no WhatsApp Business API. One section per AI app, with what we tested ourselves and the date we tested it.

> **Disclosure:** this list is maintained by [WA MCP](https://wa-mcp.com/?utm_source=connect-whatsapp-to-ai&utm_medium=github), one of the services listed. Every other service's facts come from its own public pages, linked below, and services are listed alphabetically. Corrections and additions are welcome as issues or pull requests.
>
> Not affiliated with or endorsed by WhatsApp LLC or Meta Platforms, Inc., OpenAI, Anthropic, xAI or Google.

## Contents

- [The short answer](#the-short-answer)
- [Personal number or WhatsApp Business API?](#personal-number-or-whatsapp-business-api)
- [How to connect WhatsApp to ChatGPT](#how-to-connect-whatsapp-to-chatgpt)
- [How to connect WhatsApp to Claude](#how-to-connect-whatsapp-to-claude)
- [How to connect WhatsApp to Grok Bot](#how-to-connect-whatsapp-to-grok-bot)
- [How to connect WhatsApp to Gemini](#how-to-connect-whatsapp-to-gemini)
- [How to connect WhatsApp to Muse](#how-to-connect-whatsapp-to-muse)
- [Claude Code, Cursor, Codex and other MCP clients](#claude-code-cursor-codex-and-other-mcp-clients)
- [Hosted options compared](#hosted-options-compared)
- [Self-hosted options](#self-hosted-options)
- [Frequently asked questions](#frequently-asked-questions)
- [For builders: prompt links that work](#for-builders-prompt-links-that-work)

## The short answer

Today, the only way to give an AI assistant access to your **personal** WhatsApp chats is a **WhatsApp MCP server**: a service that links your number as a linked device (like WhatsApp Web) and offers your chats to the AI through the [Model Context Protocol](https://modelcontextprotocol.io). You add it to your AI app as a custom connector, then scan a QR code with your phone.

- **No code, hosted:** pick a hosted service from [the table below](#hosted-options-compared). Setup takes a few minutes.
- **Your messages never leave your computer:** [self-host](#self-hosted-options) one of the open-source servers. It needs a developer setup, and ChatGPT, claude.ai and Grok can't reach a server that runs only on your computer.
- **You're a business messaging customers at volume:** that's the official WhatsApp Business Platform, not this list.

Every personal-number option is unofficial. See [Can my number get banned?](#can-my-number-get-banned)

## Personal number or WhatsApp Business API?

| | Personal number (this list) | WhatsApp Business Platform (Cloud API) |
|---|---|---|
| Which number | The WhatsApp or WhatsApp Business **app** on your phone | A separate number registered with Meta |
| Reads your existing chats | Yes | No |
| Who it's for | One person or a small business using their own phone | Businesses messaging customers at scale |
| Official | No: an unofficial linked device | Yes |
| Cost | Free tiers, paid plans from about $4/month | Meta's per-message fees, usually plus a provider's fee |

The "WhatsApp" connectors some AI apps show in their catalogs (for example Grok Bot's WhatsApp Business connector, which asks for a business account ID and an access token) are Business API connectors: they don't read the chats on the phone you already use.

## How to connect WhatsApp to ChatGPT

*Last tested: November 21, 2026, on a ChatGPT free plan.*

- **Plan:** works on ChatGPT's free plan.
- **Device:** connectors can only be **added** in a browser on a computer (or the desktop app). ChatGPT's mobile app can't add one. Once added, it works in the mobile app too, since it follows your ChatGPT account.
- **Steps:** add a custom app (connector) in ChatGPT's settings with the service's MCP URL. The menu names change often; ChatGPT can walk you through it if you ask. If the URL already contains your key (`?token=…`), choose **No authentication**: ChatGPT keeps the query string. Services without a key in the URL use OAuth: you sign in when you click **Connect**.
- **Same chat:** ChatGPT can use the new connector in the chat where you added it; no new chat needed.
- **Codex** (ChatGPT's coding agent) adds MCP servers with one terminal command instead.

**Hosted options with documented ChatGPT setup** (as of their pages on Nov 16, 2026): Automata, Blueticks, BotChatter, ConnectChats, CoraPilot, finereli (read-only), Pluggzy, WA MCP ([guide](https://wa-mcp.com/blog/how-to-connect-chatgpt-to-whatsapp?utm_source=connect-whatsapp-to-ai&utm_medium=github)), WhatsMCP.

## How to connect WhatsApp to Claude

*Last tested: November 14, 2026.*

- **Plan:** any Claude plan. The free plan allows **one** custom connector; on Team and Enterprise, an organization owner adds it first.
- **Steps:** Customize → Connectors → **Add custom connector**, paste the MCP URL, click **Add**.
- **Everywhere at once:** a connector belongs to your Claude account, so after adding it once it shows up on claude.ai, the desktop app, the mobile apps, Cowork and Claude Code.
- **Android:** "Add to Claude" web links don't open the Android app (the iPhone app does take them). On Android, add it in the app under Settings → Connectors → **+** → Add custom connector.
- **Desktop app:** the `claude://claude.ai/new?q=` link opens the app but fills nothing (tested Nov 14, 2026); `claude.ai/new?q=` in a browser does.

**Hosted options with documented Claude setup** (Nov 16, 2026): Automata, Blueticks, BotChatter, ConnectChats, CoraPilot, finereli (read-only), Pluggzy, WA MCP ([guide](https://wa-mcp.com/blog/how-to-connect-claude-to-whatsapp?utm_source=connect-whatsapp-to-ai&utm_medium=github)), WhatsMCP. Claude Desktop can also run the self-hosted [lharries/whatsapp-mcp](https://github.com/lharries/whatsapp-mcp) locally.

## How to connect WhatsApp to Grok Bot

*Last tested: November 3, 2026, on a paid Grok Bot.*

- **Plan:** Grok Bot is included with Premium, Super and Ultra on The X Subscription, not Plus or Free ([xAI Grok Bot FAQ](https://docs.x.ai/grok-bot/faq), Nov 16, 2026).
- **Steps:** you can ask Grok Bot in a chat to add a custom MCP server (name + URL). It shows an **Allow** message; once you allow it, the server stays saved under **Connect apps → Connected** for later chats.
- **One chat is enough:** Grok Bot can use the new server in the same chat.
- **Grok on grok.com** (not Grok Bot) adds custom connectors in its own settings ([xAI connectors docs](https://docs.x.ai/grok/connectors)).

**Hosted options with documented Grok Bot setup** (Nov 16, 2026): Automata, Blueticks (says it hasn't run a full Grok Bot sign-in), BotChatter, Pluggzy, WA MCP ([guide](https://wa-mcp.com/blog/how-to-connect-grok-bot-to-whatsapp?utm_source=connect-whatsapp-to-ai&utm_medium=github)). ConnectChats and WhatsMCP document Grok on grok.com; finereli says Grok works like any MCP client.

## How to connect WhatsApp to Gemini

*Last tested: December 7, 2026, on a Gemini free plan, from Mexico.*

- **Plan:** custom apps work on Gemini's free plan. Google's help page lists the US, but it worked from Mexico. They need a personal Google account with Gemini's activity history turned on.
- **Device:** custom apps can only be **added** on gemini.google.com on a computer (not in the phone app, and not Developer Mode on a phone). Once added, it works in the phone app too.
- **Steps:** [gemini.google.com/customize/connectors](https://gemini.google.com/customize/connectors) → **+ Custom** (top right, next to the search bar) → paste the MCP URL → Next → Connect. No **+ Custom** button? Use [Developer Mode](https://gemini.google.com/devmode) → Create new → connect an MCP server.
- **Don't name it "WhatsApp":** Gemini has a built-in WhatsApp app, and typing *@WhatsApp* picks Google's app instead of yours.
- **No prompt links:** Gemini ignores `?q=` and `?prompt=`, so a setup prompt has to be pasted by hand.

**Hosted options with documented Gemini setup:** WA MCP ([guide](https://wa-mcp.com/blog/how-to-connect-gemini-to-whatsapp?utm_source=connect-whatsapp-to-ai&utm_medium=github)). None of the other hosted services below documented Gemini when we checked their pages (Nov 16, 2026); tell us if that changed.

## How to connect WhatsApp to Muse

*Last tested: November 3 and December 4, 2026.*

- **Computer:** Muse's native connector signs in with OAuth: you click **Connect** and approve on the service's page.
- **Phone app:** OAuth asks for a client ID, so on a phone use a service that gives you a **key** to paste in Muse's key field (sent as a Bearer token). Muse won't read a key from the chat itself.
- **Prompt links:** `muse.ai/chat?prompt=` fills a chat without sending it; the phone app opens an **empty** chat if the prompt is over 512 characters.
- The connector is saved to your Muse account (Settings → Connectors) and works on both phone and computer.

**Hosted options with documented Muse setup** (Nov 16, 2026): Automata, ConnectChats, Pluggzy, WA MCP ([guide](https://wa-mcp.com/blog/how-to-connect-muse-to-whatsapp?utm_source=connect-whatsapp-to-ai&utm_medium=github)).

## Claude Code, Cursor, Codex and other MCP clients

These add a remote MCP server with a URL (and, for some services, a Bearer header) in their settings or with one command.

| Client | Hosted options with documented setup (Nov 16, 2026) |
|---|---|
| Claude Code | Blueticks, finereli, Pluggzy, Automata, WA MCP (a connector added on claude.ai also shows up in Claude Code) |
| Cursor | Automata, Blueticks, BotChatter, Pluggzy, WA MCP, WhatsMCP |
| Codex | Pluggzy, WA MCP |
| Any MCP client | Most hosted services give a plain MCP URL that works in any client supporting remote MCP |

## Hosted options compared

Services that link the number you already use as a linked device. Prices in US dollars, from each service's own pages **as of November 16, 2026**; they change often, so check before you buy. A full, sourced comparison (privacy, storage, features) is in [this post](https://wa-mcp.com/blog/best-whatsapp-mcp?utm_source=connect-whatsapp-to-ai&utm_medium=github) (written by WA MCP).

| Service | Free tier | Paid from | Sends messages | Per-chat controls | Message storage |
|---|---|---|---|---|---|
| [Automata](https://www.getautomata.app/whatsapp-mcp) | 1 connection, recent history | $19/mo | Text, only if allowed, only to allowed chats | Yes, per token | Not stated |
| [Blueticks](https://blueticks.co/mcp) | 5 requests / 6 h | $7/user/mo (yearly) | Yes, incl. scheduling and campaigns | Not documented | Not stated |
| [BotChatter](https://botchatter.ai/) | Read-only, 100 requests/day | $10/mo | Paid plans, each send approved | Yes | Not stated |
| [ConnectChats](https://connectchats.com/pricing) | Yes, no time limit, 30 days of messages | Pro listed, not on sale | Each send approved; auto-send per chat | Yes | 30 days (free), encrypted with a passkey-wrapped key |
| [CoraPilot](https://corapilot.com/) | No, 7-day trial | $39/yr | Yes, on your instruction | None documented | While connected |
| [finereli](https://whatsapp.finereli.com/) | Free beta, 200 people | None (open source) | **No, read-only** | None | Until you delete |
| [Pluggzy](https://pluggzy.com/docs/channels/whatsapp) | No, 3-day trial | $10/mo | Off until you allow it | Sending on/off per AI app | No copy kept |
| [WA MCP](https://wa-mcp.com/?utm_source=connect-whatsapp-to-ai&utm_medium=github) | Yes, no time limit: read, search, text replies (with a label) | $4/mo (yearly) | Free: replies; Pro: new chats, files, scheduling | Yes, per key, plus read-only keys | 90 days |
| [WhatsMCP](https://whatsmcp.com/plans) | 30 messages/day, 3 days of history | $10/mo | Yes | Tool set by plan | 3–30 days (personal plans) |

More hosted services, not reviewed here: WhatSync, Perisclaw, Circles, wa2agent, Wassenger, 2Chat, Whapi.Cloud, GREEN-API (see [awesome-whatsapp-mcp](https://github.com/rosroyros/awesome-whatsapp-mcp)).

## Self-hosted options

Run on your computer or your own cloud account: no third party keeps your messages. Still an unofficial linked device, and whatever the AI reads goes to the AI provider.

| Project | Runs where | Reads / sends | Works in ChatGPT / claude.ai |
|---|---|---|---|
| [lharries/whatsapp-mcp](https://github.com/lharries/whatsapp-mcp) | Your computer (Go + Python) | Read, search, send | No, local only (Claude Desktop, Cursor) |
| [verygoodplugins/whatsapp-mcp](https://github.com/verygoodplugins/whatsapp-mcp) | Your computer | Read, send, voice-note transcription | Only if you expose it yourself |
| [finereli/whatsapp-mcp](https://github.com/finereli/whatsapp-mcp) | Your Cloudflare account | Read only | Yes |
| [zapgate](https://github.com/ribeirogab/zapgate) | Docker | Read; sends after you approve each one | Yes, with a public HTTPS address |
| [Automata](https://github.com/ju-li/automata-mcp) | Railway / Docker | Read, send text, per-chat tokens | Yes |

## Frequently asked questions

### Can I connect my personal WhatsApp to ChatGPT, Claude or Grok?

Yes, with a WhatsApp MCP server (hosted or self-hosted) added as a custom connector. There is no official way: Meta's API is for business numbers only.

### Do I need the WhatsApp Business API?

No. The services in this list link the WhatsApp or WhatsApp Business **app** on your phone. The Business API is a separate, official route for businesses messaging customers from a registered number, and it can't read your existing chats.

### Do I need to code?

Not with a hosted service: you paste a URL (or a prompt) into your AI app and scan a QR code. Self-hosting needs a developer setup.

### Can I do it from my phone only?

Depends on the AI app. Claude (iPhone and Android app), Grok Bot and Muse (with a key) can add a connector on a phone. ChatGPT and Gemini need a computer once to add it; after that it works on the phone.

### Can my number get banned?

WhatsApp's help center says linking your account to unofficial apps violates its terms and can get the account temporarily or permanently banned, or restricted from linking devices ([WhatsApp Help Center](https://faq.whatsapp.com/1217634902127718)). Every option in this list is an unofficial linked device, including read-only ones, and none can promise a number won't be restricted. Bulk or unsolicited sending raises the risk; several services pace or limit sends for that reason.

### Is my data private?

Hosted services keep a copy of your messages on their servers (except Pluggzy, which says it keeps none), and whatever the AI reads goes to the AI provider. Check each service's privacy policy; the [full comparison](https://wa-mcp.com/blog/best-whatsapp-mcp?utm_source=connect-whatsapp-to-ai&utm_medium=github) lists where each one stores messages and for how long.

### What if WhatsApp asks for a passkey when linking?

WhatsApp asks some accounts to confirm a new linked device with a passkey after the QR code. That step only works on WhatsApp's own website, so a service needs a way around it; check whether yours documents one. WA MCP offers an optional Chrome extension for it.

## For builders: prompt links that work

Links that open an AI app with a prompt filled in (never sent). Mostly undocumented, tested by hand on the dates shown.

| AI app | Link | Notes |
|---|---|---|
| ChatGPT | `https://chatgpt.com/?q=<text>` | Fills the chat in a browser and in the phone app (Nov 14, 2026) |
| Claude | `https://claude.ai/new?q=<text>` | Browser and Android app; the desktop app's `claude://claude.ai/new?q=` opens but fills nothing (Nov 14, 2026) |
| Grok Bot | `https://cursor.com/grok-bot/link/v1/prompt?text=<text>` | One line only: a newline fills nothing. Leave out `id`. With the app closed, the first click only opens it. An unsent draft blocks it. The `grokbot://` scheme did nothing on a phone (Nov 3, 2026) |
| Cursor | `cursor://anysphere.cursor-deeplink/prompt?text=<text>` | [Documented](https://cursor.com/docs/reference/deeplinks); keep prompts plain (`&` and `+` reported to break it) (Nov 14, 2026) |
| Codex | `codex://threads/new?prompt=<text>` | Official scheme |
| Muse | `https://muse.ai/chat?prompt=<text>` | `q` and `text` ignored; phone app drops prompts over 512 characters (Nov 2026) |
| Gemini | none | `?q=` and `?prompt=` ignored (Dec 7, 2026) |

---

Found something out of date? Open an issue or a pull request with a link to the source. Last full review: December 10, 2026.
