# StoreHub KB — article collection for Claire (Sales Coordinator bot)

Hi Raegel — this is the article collection to base Claire's hardcoded answers on.
Point your Claude Code at this folder and let it decide what's relevant.

## What's here

| Path | What it is |
|---|---|
| `articles/` | **715 published English help-centre articles.** Each file = article title, metadata, FIN performance metrics, and the full body. This is the raw source of truth. |
| `starting-cut/` | *Optional.* A first curated pass I (Andrea's KB tooling) already made — 154 prospect-facing feature descriptions (`content/` markdown + `data/features.json`) with pricing stripped. Use it as a head start, or ignore and start fresh. See `starting-cut/SCOPE.md`. |

Every article file also links to its live version on care.storehub.com — always the current wording.

## Brief for your Claude Code (please give it this context)

- **Who Claire serves:** *prospects who haven't onboarded yet* + merchants looking to expand. This is a **sales** bot, not support.
- **So filter accordingly:** these articles are mostly *post-sale support how-tos* written for existing merchants. What's useful for a sales bot is the **"Who is this for?"** and **"Overview"** blurbs at the top of each article — the *what it does / who it's for* content. The step-by-step how-tos, troubleshooting, and refund/void/migration articles are generally **not** what a prospect needs.
- **Hard rule — NO pricing.** Do not surface prices, plan-tier names, or anything price-adjacent. (The `starting-cut/` already has these scrubbed.)
- **Keep it bounded (per Ben):** Claire should answer *"what does StoreHub do / does it support X / which industries / which countries"* and **route anything deeper to a StoreHub rep** ("book a demo / talk to us"). Don't try to make it answer everything.

## Reading the metrics (optional, for prioritising)

Each article shows **Times cited by FIN** (how often the help bot used it in 6 months → how often people ask about it) and **Resolution rate**. Higher citations = higher-interest topics. Priority hints only — not the answers.

## Notes

- **Snapshot cached 2026-05-21.** For anything newer, the live link in each file is current.
- **English + published only.** Draft/unpublished articles were left out on purpose (not live).

Questions → Andrea.
