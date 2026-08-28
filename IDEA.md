# Where this came from

Catalogue entry [#272](https://forum.sproutos.me) in r/ideabank, ranked
**94 of 100** by `ops/rank/rank100.py` with score 3
(signals: compulsion; source: consumer-appstore).

> #272 — Password managers: LastPass 3.65/8,932 and 1Password 3.82/1,802 against Bitwarden 4.58/9,352

## Product
Storing passwords. From the Mozilla Add-ons API today:
| Extension | Daily users | Rating |
|---|---|---|
| **Bitwarden** | **948,304** | **4.58 / 9,352** |
| **LastPass** | 378,227 | **3.65 / 8,932** |
| **1Password** | 358,977 | **3.82 / 1,802** |
| Keeper | 62,494 | 4.21 / 903 |
| Firefox Relay (email masking) | 237,835 | 4.16 / 2,233 |

## Why it works
**Bitwarden — open-source, free tier, self-hostable — has more users than LastPass and 1Password combined and rates almost a full star above both.**
LastPass's position is the most instructive thing here. It was the category leader; it disclosed a serious breach affecting customer vaults in 2022, and its rating is now 3.65 across 8,932 ratings.
> **In a trust category, a single failure is permanent.** There is no feature roadmap that recovers a password manager's reputation, because the product *is* the trust. That is a different competitive dynamic from every other entry in this catalogue, and it means incumbency is far less protective than it looks.
1Password at 3.82 is the other lesson: a well-regarded product whose extension rating collapsed after a rewrite. **In a trust category, changing the thing people rely on is itself a risk.**

## Market
Universal, growing, and increasingly compulsory as employers and insurers mandate password managers.

## Niche
- **Passkeys are a live transition.** The industry is mid-migration from passwords to passkeys, and the tooling, recovery flows and cross-device stories are all unsettled. **A transition with a published direction and no settled winner is the #169 shape**
- **Shared credentials for small teams and families**, which is where the free browser managers fail completely and where agencies (#271) currently share passwords in spreadsheets
- **Credential handover and offboarding evidence** — proving an ex-employee's access was revoked, which is an audit artefact and the thing every small business gets wrong
- **Email masking** (Firefox Relay, 237,835 users) and phone masking as adjacent privacy products
- **Cyber-insurance and Cyber Essentials evidence**: UK Cyber Essentials certification requires specific password and access controls, and small firms must **evidence** them to get certified. That is a document a certifying body accepts

## Why we might not win
Free, excellent incumbents and browser-native alternatives set the price at zero, and **the security bar for a new entrant is unforgiving — this is a category where being nearly right is a catastrophe.** The evidence-and-certification cuts sit beside the vault rather than inside it, and they are where a small builder can operate safely.

---

**This is storefront evidence, not verified pain.** Learnings Part IV checked five
catalogue entries against what users actually say in their own forums; four failed.
Before writing product code here, do that check: search the trade's own forum in
their vocabulary, and quote a real complaint. If you cannot find one, kill this repo.
