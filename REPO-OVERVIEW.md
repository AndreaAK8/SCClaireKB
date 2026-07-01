# Claire Sales KB — what this GitHub repo covers

> Source content for the **Claire SC (Sales Coordinator)** chatbot. Audience = **prospects who haven't onboarded** + merchants looking to expand. A **sales** bot, not support — bounded on purpose (per Ben): Claire answers *"what does StoreHub do?"* and routes the rest to a rep.

## Repo structure

| Path | What it is |
|---|---|
| `README.md` | Brief for Raegel's Claude Code — audience, guardrails, how to use. |
| `articles/` | **715 published English** help-centre articles. Each file = title + metadata + FIN performance metrics + full body. The raw source of truth. |
| `starting-cut/` | *Optional.* A first curated pass — **154 prospect-facing feature descriptions** (markdown + `features.json`), with pricing already stripped. A head-start, ignorable. |

## Guardrails baked into the brief

- **No pricing, ever** — no prices, no plan-tier names (scrubbed & verified in `starting-cut/`).
- **Not support how-tos** — the useful part for a sales bot is each article's *"Who is this for?"* + *"Overview"* blurb; troubleshooting / refunds / migrations are not what a prospect needs.
- **Route-to-rep fallback** — anything beyond "what it does" → "book a demo / talk to a StoreHub rep."

## Topic coverage — 715 articles in `articles/`

| Product area | Articles |
|---|---|
| Getting Started & Onboarding | 19 |
| POS App | 47 |
| Online Store & Beep (QR Order, Webstore) | 177 |
| Payments & StoreHub Pay | 37 |
| Products & Inventory | 57 |
| Promotions & Discounts | 22 |
| Membership, Loyalty & Customers | 38 |
| Reports & Analytics | 24 |
| Hardware & Devices | 37 |
| Food Delivery Integrations | 9 |
| Integrations & Add-ons | 14 |
| BackOffice & Store Settings | 25 |
| Employees & Staff | 11 |
| Compliance & Regional | 34 |
| Account & Setup | 23 |
| Other / General | 141 |
| **Total** | **715** |

## Notes

- Snapshot cached **2026-05-21**; each article file links to its live care.storehub.com version (always current).
- **English + published only.** 1,077 draft/unpublished articles were excluded on purpose (not live).
- Each article carries **FIN metrics** (times cited, resolution rate) — useful only as priority hints, not answers.