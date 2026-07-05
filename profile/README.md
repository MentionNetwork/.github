<div align="center">

# Mention Network

**See how AI sells your products.**

Open-source AI Visibility tooling for e-commerce: check how visible your store, products, or brand are in AI answers — ChatGPT, Gemini, Perplexity, Google AI Mode and whatever ships next — and learn what to fix.

</div>

---

## Why this exists

Shoppers increasingly ask AI instead of searching. When someone asks *"where to buy PDRN collagen serum in Dubai"*, an AI names a handful of stores — and either yours is one of them, or a competitor's is. Most store owners have no idea which. We're building the open tooling to change that.

## The pieces

| Repo | What it is |
|---|---|
| ⭐ [**visibility-engine**](https://github.com/MentionNetwork/visibility-engine) | The engine: question packs → AI sampling → mention & citation detection → visibility report (+ PDF). Monorepo with server, web viewer, CLI, and macOS app. |
| [**registry**](https://github.com/MentionNetwork/registry) | Community index: packs, connectors, site-detection patterns, and the AI engine catalog. Submit yours via PR. |
| [**pack-template**](https://github.com/MentionNetwork/pack-template) | Write a question pack for your industry — pure YAML, no code. Click "Use this template". |
| [**connector-template**](https://github.com/MentionNetwork/connector-template) | Build a connector for your platform (audit + apply fixes). Click "Use this template". |
| [**desktop-releases**](https://github.com/MentionNetwork/desktop-releases) | macOS app downloads & auto-update feed. |

## Four ways to use it

- 🖥️ **Desktop app** — paste a URL, get a report. For store owners.
- 🐳 **Self-host** — `docker compose up`. For teams.
- ⌨️ **CLI** — visibility checks in CI, Lighthouse-style. For developers.
- 📦 **Library** — build on the engine. For makers.

Bring your own OpenRouter key (free path, pay providers directly) or plug in Mention Cloud for managed sampling, geo-located answers, and engines without APIs.

## Extensible by design — as data, not code

- **Packs** = the questions (base per vertical + industry-specific), pure YAML → `mn-pack-*`
- **Connectors** = read/write site access per platform (Shopify, WordPress, marketplaces…) → `mn-connector-*`
- **Engines** = a registry-delivered catalog; new LLMs are config entries, not releases

## Licensing, honestly

The engine is [FSL-1.1-ALv2](https://fsl.software) — free to use, self-host, fork, and modify; you can't sell a competing product with it for 2 years, then each version automatically becomes Apache-2.0. The pack format and connector SDK are plain Apache-2.0 so the ecosystem can build on them freely, forever. We think that's a fair trade, and we wrote it down plainly instead of hiding it.

---

<div align="center">

**Start with a [pack for your industry](https://github.com/MentionNetwork/pack-template) — it's just YAML.**

Made by the team behind [mention.network](https://mention.network)

</div>
