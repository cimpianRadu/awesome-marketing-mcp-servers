# Awesome Marketing MCP Servers

> Model Context Protocol servers that connect Claude, Cursor, Codex and other agents to the
> platforms marketers actually run on — ads, email, CRM, SEO, social, CMS, analytics, e-commerce.

41 servers, 15 of them hosted remotely — a URL to connect to, nothing to install.
Every entry links to a setup page with the client config, the full tool list, and which of those
tools can write to your account.

Generated from the [vibe-market.ing MCP directory](https://vibe-market.ing/mcps) — last updated 2026-11-06.

## Legend

- ☁️ hosted remote server — connect over a URL
- 📦 installable package — you run it yourself
- 🆓 free · 🧩 freemium · 💵 paid plan required
- ⭐ GitHub stars, where the server has a public repo

## Contents

- [Ads](#ads) (3)
- [Analytics](#analytics) (2)
- [Automation](#automation) (3)
- [Content & CMS](#content--cms) (12)
- [CRM](#crm) (3)
- [Design](#design) (1)
- [E-commerce](#e-commerce) (2)
- [Email](#email) (3)
- [Research](#research) (3)
- [SEO](#seo) (5)
- [Social](#social) (5)

## Ads

- **[Google Ads MCP Server](https://github.com/googleads/google-ads-mcp)** 📦 🆓 1.1k⭐
  Google maintains an official Google Ads MCP server at googleads/google-ads-mcp. It's a Python server you run yourself with pipx.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/google-ads-mcp)

- **[Meta Ads MCP Server](https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-mcp-server/ads-mcp-server-overview)** ☁️ 🆓
  Meta shipped its own Ads MCP server in April 2026. It's hosted at https://mcp.facebook.com/ads, you sign in with Facebook, and Claude gets access to your ad accounts.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/meta-ads-mcp)

- **[TikTok MCP Server](https://business-api.tiktok.com/portal/docs/tiktok-ads-mcp-server/v1.3)** ☁️ 🆓
  TikTok now has an official MCP server. It was announced at TikTok World in May 2026 and it's live: the TikTok for Business MCP Server wraps about 400 TikTok API for Business endpoints as tools.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/tiktok-mcp)

## Analytics

- **[Google Analytics MCP Server](https://github.com/googleanalytics/google-analytics-mcp)** 📦 🆓 3.6k⭐
  The Google Analytics MCP is Google's own server, published under the googleanalytics GitHub org. It's a local Python server (analytics-mcp on PyPI) that talks to the GA4 Admin API and Data API, so Claude can list your properties, run reports and check realtime traffic without...
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/google-analytics-mcp)

- **[Supabase MCP Server](https://github.com/supabase/mcp)** 📦 🧩 3.0k⭐
  Hook your Supabase database into Claude. Query customer data, run SQL, manage tables, generate TypeScript types.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/supabase-mcp)

## Automation

- **[n8n MCP Server](https://github.com/czlonkowski/n8n-mcp)** 📦 🆓 23.2k⭐
  There are two n8n MCP servers and they do different jobs. n8n itself ships an instance-level MCP server (Settings → Instance-level MCP) on both Cloud and self-hosted.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/n8n-mcp)

- **[Slack MCP Server](https://github.com/korotovsky/slack-mcp-server)** 📦 🆓 1.9k⭐
  There are two Slack MCP servers worth your time. Slack now runs an official hosted server at https://mcp.slack.com/mcp, and it works as a connector in Claude, ChatGPT, Cursor and Perplexity.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/slack-mcp)

- **[Zapier MCP Server](https://github.com/zapier/zapier-mcp)** ☁️ 🧩 453⭐
  Zapier MCP is a hosted server run by Zapier, so there's nothing to install. You create a server at mcp.zapier.com, pick the exact actions Claude is allowed to run (say, "Add row to Google Sheets" or "Create Mailchimp campaign"), connect the app accounts, then hook it up to you...
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/zapier-mcp)

## Content & CMS

- **[Contentful MCP Server](https://github.com/contentful/contentful-mcp-server)** 📦 🆓 62⭐
  Manage your Contentful CMS from Claude Code. Official server for content types, entries, assets, and locales.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/contentful-mcp)

- **[ElevenLabs MCP Server](https://elevenlabs.io/docs/eleven-agents/operate/hosted-mcp)** ☁️ 🧩
  ElevenLabs moved its MCP server to a hosted endpoint at https://api.elevenlabs.io/v1/mcp. You sign in with OAuth, so no API key ends up in a config file, and it's listed in Claude's connectors directory.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/elevenlabs-mcp)

- **[fal.ai MCP Server](https://github.com/luminarylane/fal-mcp-server)** 📦 🆓 61⭐
  Connects Claude to fal.ai's 600+ AI models. Generate images, video, and audio without leaving your editor.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/nano-banana-mcp)

- **[Figma MCP Server](https://github.com/figma/mcp-server-guide)** 📦 🧩 2.2k⭐
  Official MCP server by Figma. Convert designs into code, extract design tokens, access components and variables — directly from Claude Code or any MCP-compatible editor.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/figma-mcp)

- **[Ghost MCP Server](https://github.com/MFYDev/ghost-mcp)** 📦 🆓 243⭐
  Ghost doesn't ship an official MCP server. The community one most people use is MFYDev/ghost-mcp, a TypeScript server published on npm as @fanyangmeng/ghost-mcp.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/ghost-mcp)

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)** 📦 🆓 34.2k⭐
  GitHub's official MCP server. Create branches, open PRs, manage issues, browse repos, and kick off workflows — all from Claude.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/github-mcp)

- **[Notion MCP Server](https://developers.notion.com/guides/mcp/overview)** ☁️ 🧩
  Notion runs its own hosted MCP server at https://mcp.notion.com/mcp. You connect it with OAuth, and Claude can then search, read, create and update anything your account can see in that workspace.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/notion-mcp)

- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)** 📦 🆓 39.2k⭐
  Official Microsoft MCP server for browser automation. Navigate websites, take screenshots, extract content, and scrape competitor pages — all from Claude Code.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/playwright-mcp)

- **[Remotion MCP Server](https://github.com/remotion-dev/remotion)** 📦 🆓 70.8k⭐
  Official Remotion MCP. Your AI editor gets full Remotion docs context, so it writes correct code for programmatic video with React.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/remotion-mcp)

- **[Webflow MCP Server](https://github.com/webflow/mcp-server)** ☁️ 🆓 140⭐
  Webflow runs an official MCP server at https://mcp.webflow.com/mcp. It's in Claude's connectors directory and ChatGPT's app directory, and Claude Code, Cursor, Windsurf and Codex can add it by URL.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/webflow-mcp)

- **[WordPress MCP Server](https://github.com/WordPress/mcp-adapter)** 📦 🧩 1.9k⭐
  There are two official WordPress MCP servers, and the right one depends on where your site lives. On WordPress.com (or a self-hosted site connected through Jetpack), Automattic runs a hosted server at https://public-api.wordpress.com/wpcom/v2/mcp/v1.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/wordpress-mcp)

- **[YouTube MCP Server](https://github.com/ZubeidHendricks/youtube-mcp-server)** 📦 🆓 593⭐
  There's no official YouTube MCP server from Google, so this is community territory. My pick is ZubeidHendricks/youtube-mcp-server, installed as zubeid-youtube-mcp-server.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/youtube-mcp)

## CRM

- **[Autotouch AI MCP Server](https://www.autotouch.ai/docs/api/connect-chatgpt-claude)** ☁️ 🧩
  Official hosted Streamable HTTP MCP server at `https://app.autotouch.ai/api/connected-apps/mcp` (OAuth 2.1, dynamic client registration). Connects Claude, ChatGPT, and Cursor to Research Tables, 5-provider enrichment, multichannel sequences, tasks, and 2-way Attio/HubSpot sync.
  [GitHub MCP companion repo →](https://github.com/Autotouch-AI/autotouch-mcp)

- **[HubSpot MCP Server](https://developers.hubspot.com/docs/apps/developer-platform/build-apps/integrate-with-the-remote-hubspot-mcp-server)** ☁️ 🆓
  HubSpot runs two official MCP servers. The remote one at https://mcp.hubspot.com is the one marketers want.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/hubspot-mcp)

- **[Salesforce MCP Server](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/hosted-mcp-servers-overview.html)** ☁️ 💵
  Salesforce has two official MCP routes, and they're for different people. Salesforce Hosted MCP Servers went GA in April 2026.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/salesforce-mcp)

## Design

- **[Canva MCP Server](https://www.canva.dev/docs/apps/mcp/)** ☁️ 🧩
  Canva ships its own MCP server, hosted at https://mcp.canva.com/mcp. Canva calls it the AI Connector.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/canva-mcp)

## E-commerce

- **[Shopify MCP Server](https://help.shopify.com/en/manual/ai-powered-tools/connecting-ai-tools/shopify-connector-for-claude)** 📦 🆓
  Three different things get called "Shopify MCP". The Shopify connector for Claude (and the Shopify plugin for ChatGPT) is Shopify's official merchant tool.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/shopify-mcp)

- **[Stripe MCP Server](https://docs.stripe.com/mcp)** ☁️ 🆓
  Stripe runs an official remote MCP server at https://mcp.stripe.com. You log in with OAuth (or pass a restricted API key), and it's listed as a connector in Claude and a plugin in ChatGPT.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/stripe-mcp)

## Email

- **[Brevo MCP Server](https://developers.brevo.com/docs/mcp-protocol)** ☁️ 🧩
  Brevo (formerly Sendinblue) runs an official MCP server at https://mcp.brevo.com/v1/brevo/mcp. You log in with a special MCP API key, and Claude gets tools from 27 modules: contacts, lists, segments, email campaigns, campaign analytics, templates, SMS and WhatsApp campaigns, p...
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/brevo-mcp)

- **[Klaviyo MCP Server](https://developers.klaviyo.com/en/docs/klaviyo_mcp_server)** ☁️ 🆓
  Klaviyo ships its own MCP server, and it's big: 260+ tools covering campaigns, flows, lists, segments, profiles, templates, coupons, reviews and reporting. The recommended version is remote at https://mcp.klaviyo.com/mcp with OAuth, so there's no API key to paste.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/klaviyo-mcp)

- **[Mailchimp MCP Server](https://github.com/AgentX-ai/mailchimp-mcp)** 📦 🆓 12⭐
  Mailchimp doesn't publish a general-purpose Marketing API MCP server you can install yourself. What it does have is an official Intuit Mailchimp connector inside Claude's connector directory (launched in mid-2026), and a separate official MCP for Mailchimp Transactional (Mandr...
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/mailchimp-mcp)

## Research

- **[Brave Search MCP Server](https://github.com/brave/brave-search-mcp-server)** 📦 🧩 1.6k⭐
  Brave Software maintains this server itself, and it's the most complete search MCP you can run for free. It gives Claude eight tools on top of Brave's independent index: web, news, images, videos, local businesses, places, an AI summarizer, and brave_llm_context, which returns...
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/brave-search-mcp)

- **[Firecrawl MCP Server](https://github.com/firecrawl/firecrawl-mcp-server)** 📦 🧩 7.8k⭐
  Firecrawl's MCP server is how I get Claude to actually read the web instead of guessing. Give it a URL and firecrawl_scrape returns clean markdown, or JSON that matches a schema you describe.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/firecrawl-mcp)

- **[Perplexity MCP Server](https://github.com/perplexityai/modelcontextprotocol)** 📦 💵 2.6k⭐
  Perplexity maintains its own MCP server and also hosts it at https://api.perplexity.ai/mcp. Point Claude Code, Cursor or VS Code at that URL with your API key and you get four tools: perplexity_search for ranked links, perplexity_ask for quick cited answers, perplexity_reason...
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/perplexity-mcp)

## SEO

- **[Ahrefs MCP Server](https://docs.ahrefs.com/en/mcp/docs/introduction)** ☁️ 💵
  Ahrefs now runs a hosted MCP server at https://api.ahrefs.com/mcp/mcp. You add that URL to Claude, ChatGPT or another client, approve the consent screen with your Ahrefs login, and the AI can pull data from the Ahrefs API: backlinks, keywords, organic traffic, the stuff you'd...
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/ahrefs-mcp)

- **[DataForSEO MCP Server](https://github.com/dataforseo/mcp-server-typescript)** 📦 💵 260⭐
  DataForSEO ships its own MCP server (dataforseo-mcp-server on npm) and hosts a remote version at https://mcp.dataforseo.com/v3/mcp. It's the budget pick for SEO data in Claude: no monthly SEO tool subscription, just a prepaid balance you spend per API call.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/dataforseo-mcp)

- **[Google Search Console MCP Server](https://github.com/AminForou/mcp-gsc)** 📦 🆓 2.1k⭐
  Google doesn't ship an official Search Console MCP. The community filled the gap, and the one most SEOs use is AminForou/mcp-gsc, with 1,600+ GitHub stars and releases as recent as September 2026.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/google-search-console-mcp)

- **[Semrush MCP Server](https://developer.semrush.com/api/v4/introduction/semrush-mcp/)** ☁️ 💵
  Semrush runs an official, hosted MCP server at https://mcp.semrush.com/v2/mcp. Nothing to install.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/semrush-mcp)

- **[Seonix MCP Server](https://seonix.ai/mcp)** ☁️ 💵
  Seonix is an SEO autopilot for small sites: it crawls your pages, reads Google Search Console, researches keyword clusters and writes articles on a schedule. The MCP server is the vendor's own, hosted at https://api.seonix.ai/mcp.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/seonix-mcp)

## Social

- **[Bluesky MCP Server](https://github.com/cameronrye/atproto-mcp)** 📦 🆓 10⭐
  Bluesky hasn't released an official MCP server. There are a handful of community ones built on the AT Protocol, and the most complete and most recently updated is cameronrye/atproto-mcp (npm: atproto-mcp).
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/bluesky-mcp)

- **[Instagram MCP Server](https://github.com/jlbadano/ig-mcp)** 📦 🆓 204⭐
  Meta has no official MCP server for organic Instagram. Its Meta Ads MCP runs Instagram ads, but it won't publish a post or read your comments.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/instagram-mcp)

- **[LinkedIn MCP Server](https://github.com/stickerdaniel/linkedin-mcp-server)** 📦 🆓 4.1k⭐
  LinkedIn doesn't publish an MCP server. There's no official Claude or ChatGPT connector either, as of September 2026.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/linkedin-mcp)

- **[Reddit MCP Server](https://github.com/karanb192/reddit-mcp-buddy)** 📦 🆓 878⭐
  Reddit doesn't ship an MCP server, so every option is community-built. My pick is reddit-mcp-buddy: it's read-only, actively maintained, installs with one npx line, and exposes five tools for browsing subreddits, searching, pulling full comment threads and profiling users.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/reddit-mcp)

- **[X (Twitter) MCP Server](https://github.com/xdevplatform/xmcp)** 📦 💵 867⭐
  Since June 30, 2026, X runs its own hosted MCP server at https://api.x.com/mcp. It exposes the X API as tools, so Claude can search posts, pull trends, look up accounts and read engagement on your posts using your own account's permissions.
  [Setup, tool list and write access →](https://vibe-market.ing/mcps/twitter-mcp)

## Why read/write matters

A server that can only read is safe to hand an agent. A server that can publish posts, edit
campaigns, change budgets or send email is not — one bad instruction and it acts on a live
account. Each setup page says which tools write, and whether the write scope can be left off.

## Contributing

Know a marketing MCP server that belongs here? Open an issue, or submit it at
[vibe-market.ing/submit](https://vibe-market.ing/submit). Servers need a public repo or vendor
documentation; no fictional entries.

## License

[MIT](LICENSE) — do what you like with the list.
