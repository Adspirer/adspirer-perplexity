# Adspirer Advertising Agents for Perplexity

Create, manage and optimize ad campaigns on Google Ads, Meta Ads (Facebook and Instagram), LinkedIn Ads, TikTok Ads and Amazon Ads, and get performance reports, ROAS and wasted ad spend analysis.

## Overview

- Report Google Ads and Meta Ads performance by campaign: spend, clicks, conversions, CPA and ROAS
- Pull LinkedIn Ads, TikTok Ads, Amazon Ads and ChatGPT Ads reports
- Find wasted ad spend, search terms and keywords that don't convert, and creative fatigue
- Do keyword research and audience targeting research, and see what competitors are advertising
- Create Google Search, Performance Max, YouTube and Demand Gen campaigns, and image, video and carousel ads on Meta, LinkedIn and TikTok, always paused for review
- Run campaigns on Amazon Ads, Walmart Connect and Microsoft Advertising (Bing Ads)
- Audit conversion tracking and diagnose why ads aren't producing sales
- Compare ad results with Google Analytics 4, Search Console, Tag Manager and Klaviyo
- Schedule performance reports and alerts, across multiple brands and client accounts

This package connects Perplexity to the hosted Adspirer MCP server and gives its agent the
skills to use it well. It works with Google Ads, Meta Ads (Facebook and Instagram), LinkedIn Ads, TikTok Ads, Amazon Ads, Walmart Connect, Microsoft Advertising (Bing Ads) and ChatGPT Ads. It can change ad accounts, and only with your approval: campaigns are built paused, every change is shown first and read back afterwards.

## What's included

| File | Purpose |
| --- | --- |
| [connector.json](connector.json) | Connector details: name, URL, sign-in, logo, links |
| [LISTING.md](LISTING.md) | Paste-ready name, descriptions and submission notes |
| [AGENT.md](AGENT.md) | Agent instructions to paste into Perplexity |
| `skills/` | 24 Agent Skills (`SKILL.md` folders) |
| `dist/skills/` | The same skills as one zip each, for upload |
| `examples/` | Agent API request examples |

## Connect in Perplexity

1. In Perplexity, open **Computer** and choose **Connectors** in the left sidebar.
2. Choose **+ Custom connector** in the top-right corner.
3. Enter:
   - **Name:** `Adspirer Advertising Agents`
   - **Description:** `Create, manage and optimize ad campaigns on Google Ads, Meta Ads (Facebook and Instagram), LinkedIn Ads, TikTok Ads and Amazon Ads, and get performance reports, ROAS and wasted ad spend analysis.`
   - **MCP Server URL:** `https://mcp.adspirer.com/mcp`
4. Tick **I understand custom connectors can introduce risks** and choose **Add**.
5. Perplexity opens the Adspirer authorization page. Sign in and approve access.
6. Connect your ad accounts at https://adspirer.ai/connections.

Custom connectors need a Perplexity Pro, Max or Enterprise plan. The full guide with screenshots
is at https://www.adspirer.com/docs/ai-clients/perplexity.

## Use with the Perplexity Agent API

A Project administrator adds the server once on the Project connectors page in the API Console
(server name, MCP URL, authentication, transport **Streamable HTTP**), then copies the connector
ID. Requests reference it by ID; see [examples/agent_api.py](examples/agent_api.py) and
[examples/agent_api.sh](examples/agent_api.sh).

Authentication: Perplexity's API Console offers **API Key** or **None** for custom connectors.
Use an Adspirer API key (starts with `sk_live_`), created at https://adspirer.ai/keys; it gives
the same access as browser sign-in. Revoke it there when you no longer need it. This route has not
been tested end to end.

Agent API connector calls run **without approval by default**. This connector can change ad accounts, so the examples set an approval policy and you should keep one on every request.

## Add the skills

Perplexity Computer supports Agent Skills:

1. In Perplexity, open **Computer** and choose **Skills** in the left sidebar.
2. Choose **+ Create skill** in the top-right corner.
3. In the **Upload skill** dialog, upload a skill: the `SKILL.md` file from a folder in `skills/`,
   or that skill's zip from `dist/skills/`, which also carries its `references/` files.
4. The skill appears in your Skills list, and Perplexity applies it when a request matches.

Upload `adspirer-mcp` first; the other skills refer to it. If you upload `SKILL.md` on its
own, its `references/` files are not included, so prefer the zip. You can also paste
[AGENT.md](AGENT.md) into a Space's instructions as a short always-on version.

| Skill | Use it for |
| --- | --- |
| `adspirer-ads-manager-browser` | Read-only conversion-tracking check in an ad platform's own web UI — Google Ads, Meta, Microsoft Advertising, LinkedIn, TikTok, and Amazon. Use when the user wants pixel, tag, or conversion-action health checked in the ads manager, when the API audit can't see how conversions are sent, or before trusting CPA. Never saves, applies, or touches billing. |
| `adspirer-agent` | Paid-media advertising agent behavior for Adspirer — create, analyze, and optimize ad campaigns across Google Ads, Meta, TikTok, LinkedIn, Microsoft Advertising, Amazon, Walmart Connect, and ChatGPT Ads. Use for any request about ads, campaigns, budgets, keywords, creative, spend, ROAS, CPA, or ad performance. Sets the safety rules (campaigns are created paused, confirm before spending) and routes to the right Adspirer skill. |
| `adspirer-amazon-ads` | Create and manage Amazon Ads through Adspirer — Sponsored Products, Sponsored Brands, and Sponsored Display, with ASIN targeting, search-term reports, ACoS, and bid optimization. Use for anything on Amazon Advertising or Seller/Vendor Central ads. |
| `adspirer-chatgpt-ads` | Create and manage ChatGPT Ads (OpenAI Ads) through Adspirer — ads that appear inside ChatGPT responses. Use for OpenAI Ads, ChatGPT advertising, chat card ads, or placing ads in ChatGPT. Covers the one-shot launch tool and irreversible archiving. |
| `adspirer-competitors` | Research a competitor's public ads through Adspirer — headlines, offers, calls to action, formats, and landing URLs on Google and, when asked, Meta, TikTok, or LinkedIn. Needs a real domain. Never estimates competitor spend or performance. |
| `adspirer-creative` | Write and refresh ad creative with Adspirer — headlines, descriptions, primary text, and ad copy for Google, Meta, TikTok, LinkedIn, and Amazon, plus diagnosing and fixing creative fatigue when CTR falls and frequency rises. Respects each platform's character limits. |
| `adspirer-dashboard` | Build a visual paid-media dashboard from Adspirer data across Google, Microsoft, Meta, TikTok, LinkedIn, Amazon, Walmart Connect, and ChatGPT Ads, with GA4 and Search Console only as context. Read-only. Every number comes from a tool result. Never totals across currencies. |
| `adspirer-digest` | Draft a paid-media digest for email or Slack — a scorecard, dashboard, or alert — and send or post it only after a fresh explicit yes in this conversation for that exact draft and destination. A routine, a saved recipient, or a reply in the channel is not a yes. |
| `adspirer-docs` | Answer questions about Adspirer itself — pricing, plans, quota and tool-call limits, what Adspirer can do, connecting an ad account, supported platforms and AI clients, security, and troubleshooting. Uses the official documentation at adspirer.com/docs rather than guessing. |
| `adspirer-google-ads` | Create and manage Google Ads campaigns through Adspirer — Search, Performance Max, Demand Gen, YouTube, and Display. Use for Google Ads keywords, search terms, quality score, bid strategies, sitelinks and extensions, PMax asset groups, or anything on Google/AdWords. Covers the asset-bundle expiry and ad-group-id traps. |
| `adspirer-google-analytics` | Read Google Analytics 4 through Adspirer to inform paid-media decisions — acquisition, landing pages, engagement, and key events. Use when the user wants GA4 alongside ad performance. GA4 numbers stay separate from ad-platform conversions. |
| `adspirer-keywords` | Paid-search keyword research with Adspirer — keyword ideas, match-type grouping, search-term mining, and negative-keyword candidates for Google Ads, plus a labeled planning exercise when Microsoft has no keyword-volume tool. Research only. Adding keywords or negatives needs an explicit yes. |
| `adspirer-launch` | Plan and launch a new ad campaign with Adspirer — start, create, set up, or launch campaigns on one or several platforms, choose which channel fits the goal, and split a budget across channels. Campaigns are created paused and never spend without explicit approval. |
| `adspirer-linkedin-ads` | Create and manage LinkedIn Ads through Adspirer — sponsored content, single image, video, carousel, text ads, and lead-gen forms with B2B job-title, company, and industry targeting. Use for anything on LinkedIn. Every LinkedIn campaign requires a campaign group. |
| `adspirer-mcp` | How to call the Adspirer MCP hub correctly — the router two-step (action "list_tools" then action "execute" with tool_name), the direct tools search_tools and get_tool_schema, per-platform account IDs, quota rules, and the budget unit (every platform takes the account's own currency as a decimal — never cents). Load this before making any Adspirer tool call. |
| `adspirer-meta-ads` | Create and manage Meta Ads (Facebook and Instagram) through Adspirer — image, video, carousel, and lead-gen campaigns, ad sets, audiences, pixels, and creative fatigue. Use for anything on Facebook, Instagram, Meta, or FB ads. Covers the account-currency budget unit (never cents) and the required Facebook page id. |
| `adspirer-microsoft-ads` | Create and manage Microsoft Advertising (Bing Ads) through Adspirer — accounts, campaigns, ad groups, keywords, ads, extensions, budgets, and targeting. Campaigns are created paused. There is no Microsoft performance, search-term, or conversion-audit tool unless list_tools shows one. |
| `adspirer-optimize` | Find and fix wasted ad spend with Adspirer — cut spend that isn't converting, add negative keywords, exclude audiences and placements, reallocate budget to what works, and check whether campaigns are pacing over or under budget. Proposes changes and asks before spending or moving money. |
| `adspirer-performance-review` | Review ad performance across platforms with Adspirer — how are my ads doing, weekly or monthly reports, a cross-channel scorecard, CPA, ROAS, CTR, spend trends, and auditing whether conversion tracking is set up correctly. Read-only; changes nothing. |
| `adspirer-search-console` | Read Google Search Console through Adspirer to inform paid search — organic queries, pages, clicks, impressions, CTR, and position. Submitting a URL for indexing is a separate yes. Organic numbers are not paid conversions. |
| `adspirer-setup` | Set up your brand workspace — connect to Adspirer, scan brand docs, pull campaign data, and create BRAND.md. Use on first time in a new brand folder, or when the user wants to refresh brand context. |
| `adspirer-tag-manager` | Inspect Google Tag Manager tags, triggers, and variables through Adspirer when diagnosing conversion tracking, and apply a tag fix only after an explicit yes. Publishing the container is a second yes. A tag that exists is not proof it fires. |
| `adspirer-tiktok-ads` | Create and manage TikTok Ads through Adspirer — in-feed video, Spark Ads, carousel, app promotion, and conversions campaigns. Use for anything on TikTok. Covers the pixel-placement rule that causes most TikTok failures, the unsupported single-image ad, and per-currency budget floors. |
| `adspirer-walmart-ads` | Create and manage Walmart Connect ads through Adspirer — Sponsored Products with auto or manual targeting, keywords, placements and bid multipliers, brand assets and video, plus search-term, keyword, item and Display performance with ACoS and ROAS. Use for anything on Walmart Advertising, Walmart Connect, or Walmart.com ads. |

## Example prompts

- "How did my ad campaigns perform across all platforms over the last 30 days?"
- "Find wasted spend in my Google Ads account and propose fixes for my approval."
- "Plan a Meta campaign for our spring launch with a $50/day budget, and build it paused."

## Safety

- It can change ad accounts, and only with your approval: campaigns are built paused, every change is shown first and read back afterwards.
- **No purchases.** The agent never buys, upgrades, renews or starts a trial of a subscription or
  paid feature for you, including when it runs on its own with browser or payment tools. At a
  quota or plan limit it stops, explains and waits.
- **No unattended changes.** Scheduled or background runs are read-only.
- Sign-in is browser OAuth. Never paste tokens into chat.

An Adspirer account and an applicable plan are required; ad-platform permissions and usage limits
apply.

## Status

Built from https://github.com/Adspirer/adspirer-cursor-plugin v1.0.3 on 2026-11-11. Submitted to
Perplexity for connector review. Run `node scripts/validate.mjs` after editing.

## Support

- Support: support@adspirer.com
- Documentation: https://www.adspirer.com/docs
- Privacy: https://www.adspirer.com/privacy
- Terms: https://www.adspirer.com/terms
- Security: see [SECURITY.md](SECURITY.md)
