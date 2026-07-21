<div align="center">

# Mention Network

**Is AI recommending your store and products?**

Mention Network is the AI visibility solution for e-commerce. See whether ChatGPT, Gemini, Google AI Mode and Claude name your store when shoppers ask where to buy, learn what holds you back, and fix it. Launching first as a Shopify app, built on open-source tooling anyone can use.

[Website](https://mention.network) · [Docs](https://docs.mention.network) · [Awesome Agentic Commerce](https://github.com/MentionNetwork/awesome-agentic-commerce)

</div>

---

## What is Mention Network?

Mention Network is an AI visibility (generative engine optimization, GEO) solution for e-commerce. It measures whether AI assistants (ChatGPT, Gemini, Google AI Mode and Claude) name your store when shoppers ask where to buy a product, in a specific location and language, then explains why you are or are not visible and helps you fix it. The product launches first as a Shopify app, listed as **Mention Network AI Visibility**, and the underlying engine is open source in this organization.

Mention Network is not an SEO rank tracker. SEO tools track Google search rankings; Mention Network measures what AI assistants actually answer when shoppers ask where to buy. That is a different channel with different rules, where trust signals and structured data matter more than keywords.

## Why this exists

Shopping is moving from *"ten blue links you rank in"* to *"one assistant that names a few stores."* When someone asks *"where to buy PDRN collagen serum in Dubai"*, an AI names a handful of retailers: either yours is one of them, or a competitor selling the same product wins the sale invisibly. Most store owners have no idea which. We build the tooling to measure it, explain it and fix it, and we track the fast-moving standards (UCP, ACP, MCP, AP2) that decide how agents buy.

## From invisible to recommended, in four steps

| Step | What it does | Status |
|---|---|---|
| 1 · **Check** | See whether AI names your store when shoppers ask where to buy: your rank, the competitors named instead, and the evidence, per product, location and language | ✅ Available now |
| 2 · **Audit** | Get a health score across 40 signals in 4 areas: Website Discoverability, Content Quality, Trust & Authority, Merchant Competitiveness | 🔜 Coming soon |
| 3 · **Plan** | Get a specific fix written for your store and product | 🔜 Coming soon |
| 4 · **Deploy** | Apply the fix in one click inside your Shopify admin, with preview, approval and undo | 🔜 Coming soon |

Built for Shopify resellers: multi-brand shops, dropshippers and regional retailers. No technical skills needed. Your first product check and audit are free, no credit card.

## The open-source pieces

| Repo | What it is |
|---|---|
| ⭐ [**ecommerce-ai-visibility-engine**](https://github.com/MentionNetwork/ecommerce-ai-visibility-engine) | The engine: question packs → AI sampling → mention & citation detection → visibility report (+ PDF), scored against competing retailers with real price/stock facts. Monorepo with server, web viewer, CLI, and macOS app. |
| 📖 [**awesome-agentic-commerce**](https://github.com/MentionNetwork/awesome-agentic-commerce) | Curated map of the agentic-commerce space: protocols (UCP, ACP, MCP, AP2), MCP servers, tools, apps and services for store owners, developers, agencies and marketers. |
| [**registry**](https://github.com/MentionNetwork/registry) | Community index: packs, connectors, site-detection patterns, and the AI engine catalog. Submit yours via PR. |
| [**pack-template**](https://github.com/MentionNetwork/pack-template) | Write a question pack for your industry: pure YAML, no code. Click "Use this template". |
| [**connector-template**](https://github.com/MentionNetwork/connector-template) | Build a connector for your platform (audit + apply fixes). Click "Use this template". |

## Four ways to use the engine

- 🖥️ **Desktop app**: paste a URL, get a report. For store owners.
- 🐳 **Self-host**: `docker compose up`. For teams.
- ⌨️ **CLI**: visibility checks in CI, Lighthouse-style. For developers.
- 📦 **Library**: build on the engine. For makers.

Bring your own OpenRouter key (free path, pay providers directly) or plug in Mention Cloud for managed sampling, geo-located answers, and engines without APIs.

## Extensible by design, as data not code

- **Packs** = the buying questions (base per vertical + industry-specific), pure YAML → `mn-pack-*`
- **Connectors** = read/write site access per platform (Shopify, WooCommerce, marketplaces…) → `mn-connector-*`
- **Engines** = a registry-delivered catalog; new LLMs are config entries, not releases

## Licensing, honestly

The engine is [FSL-1.1-ALv2](https://fsl.software): free to use, self-host, fork, and modify; you can't sell a competing product with it for 2 years, then each version automatically becomes Apache-2.0. The pack format and connector SDK are plain Apache-2.0 so the ecosystem can build on them freely, forever. We think that's a fair trade, and we wrote it down plainly instead of hiding it.

## FAQ

**Which AI assistants does Mention Network cover?**
ChatGPT, Gemini, Google AI Mode and Claude, with new engines added as config entries through the registry, not code releases.

**Who is Mention Network for?**
Shopify merchants who resell products: multi-brand retail shops, dropshippers and regional retailers. It works for any industry and any country; English-language markets are best supported today.

**Is Mention Network free?**
Your first product check and audit are free, no credit card. After that, actions that use AI consume credits; viewing reports again is always free.

**What is AI visibility?**
AI visibility (also called generative engine optimization, or GEO) is whether AI assistants mention or recommend your store and products in their answers. It is the AI-era equivalent of search ranking: shoppers ask AI where to buy, and only the stores the AI names get the sale.

## Official links

| Channel | Link |
|---|---|
| Website | [mention.network](https://mention.network) |
| Documentation | [docs.mention.network](https://docs.mention.network) |
| X / Twitter | [x.com/mention_network](https://x.com/mention_network) |
| Crunchbase | [crunchbase.com/organization/mention-network](https://www.crunchbase.com/organization/mention-network) |
| Indie Hackers | [indiehackers.com/product/mention-network](https://www.indiehackers.com/product/mention-network) |
| SaaSHub | [saashub.com/mention-network](https://www.saashub.com/mention-network) |
| G2 | [g2.com/products/mention-network](https://www.g2.com/products/mention-network) |
| Shopify App Store | Coming soon (Mention Network AI Visibility) |

---

<div align="center">

**New here?** Start with the [website](https://mention.network) or the [docs](https://docs.mention.network). Building something? Explore [awesome-agentic-commerce](https://github.com/MentionNetwork/awesome-agentic-commerce) or write a [pack for your industry](https://github.com/MentionNetwork/pack-template): it's just YAML.

Made by the team behind [mention.network](https://mention.network)

</div>
