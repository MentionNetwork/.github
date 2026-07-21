<div align="center">

# Mention Network

**Is AI recommending your store and products?**

Mention Network is the AI visibility solution for e-commerce. See whether ChatGPT, Gemini, Google AI Mode and Claude name your store when shoppers ask where to buy, learn what holds you back, and fix it. Launching first as a Shopify app, built on open-source tooling anyone can use.

</div>

---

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

## The pieces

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

---

<div align="center">

**New here?** Start with the [website](https://mention.network) or the [docs](https://docs.mention.network). Building something? Explore [awesome-agentic-commerce](https://github.com/MentionNetwork/awesome-agentic-commerce) or write a [pack for your industry](https://github.com/MentionNetwork/pack-template): it's just YAML.

Made by the team behind [mention.network](https://mention.network)

</div>
