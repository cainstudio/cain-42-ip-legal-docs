# Putting the IP Inside FIRME AI CORPORATION — Contribution Process

**Owner:** Vincent Noriega · **Entity:** FIRME AI CORPORATION, a California corporation (General Stock)
**SOS document/payment No.:** B20260464845 (founder-attested, 2026-10-16)
**Status:** draft process · **Not legal or tax advice.** Have a startup attorney and a CPA review before signing/filing.

---

## 0. The one thing to get straight first

**$470,000 is not "the IP value."** It is the **fair market value of the whole 100% equity interest** in the venture
(`artifacts/valuation/APPRAISAL_STYLE_VALUATION_2026-10-14.md`). The IP is the *source* of that value, but the figure
was derived by valuing the equity, not by appraising each asset.

Consequences:

- You **do not** "put $470,000 on the books" of FIRME AI with a journal entry. That is not how a founder's
  contribution of self-created IP is accounted for or taxed.
- What you actually do is **assign the IP** to the corporation in exchange for **founder stock** (an IRC §351
  exchange). That is the legal act that puts the IP inside FIRME AI.
- The **$470,000 (or a better, independent number)** is used to (a) evidence the value of what was contributed,
  (b) document the stock issuance and the cap table, and (c) support the §351 statement — **not** as a balance-sheet
  intangible.

---

## 1. The legal transfer (the real act)

Do this **now** — until it is done, a buyer or investor is buying from an individual with title risk, and the
corporation holds nothing.

| Step | Action | Document |
|---|---|---|
| 1 | **Assignee name — DONE.** The schedule (`docs/legal/FIRME_AI_TECHNOLOGY_ASSIGNMENT_SCHEDULE.md`) now names **FIRME AI CORPORATION, a California corporation** (it had been drafted for a Delaware corporation). Confirm it matches the stamped Articles. | schedule updated ✓ |
| 2 | **Execute a Technology Assignment Agreement** between **Vincent Noriega (individually)** and **FIRME AI CORPORATION**. Assign the technology and assets in the schedule: repo + history, `platform-gateway/`, PBFT engine, `cain/`, MCPGate, ClawX, SDKs, verifiers, tests, docs, protocols/schemas, evidence bundles, keys/credentials, domains (`cainstudio.online`, `mcpgate.online`, `clawx.click`), accounts, trademarks/names (CAIN, CAIN-42, MCPGate, ClawX, FIRME AI), and inventions/patent rights. Exclude third-party OSS and general skills. | `docs/legal/FIRME_AI_TECHNOLOGY_ASSIGNMENT_SCHEDULE.md` → signed |
| 3 | **Board / initial-directors consent** authorizing the company to (a) accept the contribution, (b) fix the value of the contributed property, and (c) issue the founder shares as consideration. | board resolution |
| 4 | **Issue founder stock** to Vincent and record it on the cap table. State the share count and price. | Founders' Stock Purchase / Issuance Agreement; stock ledger || 5 | **If the stock is subject to vesting/restrictions, file an IRC §83(b) election within 30 days** of issuance. This is easy to miss and very costly to fix. | IRS §83(b) election (mail, certified) |

**Keys and credentials move privately** — never written into a public exhibit. Rotate the signing keys after
transfer so the company, not the individual, controls them.

---

## 2. The tax treatment (what the $470k does and does not do)

Assumptions: Vincent transfers property solely for stock and, immediately after, owns ≥ 80% of the company
(100% here), so the transaction is a **§351 contribution to a controlled corporation**.

| Item | Rule | Effect here |
|---|---|---|
| Gain/loss to Vincent | **IRC §351(a)** — no gain/loss on transfer of property for stock if the transferors control the corporation (≥80%) immediately after | **No taxable gain** on the contribution (subject to the §351(e) investment-company exclusion, which should not apply to an operating company) |
| Vincent's basis in the stock | **IRC §358** — substituted (carryover) basis: his basis in the IP carries over to the stock | His stock basis ≈ his basis in the IP (near $0 for self-developed code); low basis = larger future gain |
| Company's basis in the IP | **IRC §362(a)** — the corporation takes the **transferor's basis** (carryover), plus any gain recognized | The company's tax basis in the IP ≈ Vincent's basis — **not** $470,000, **not** $16.87M |
| Reporting | **Treas. Reg. §1.351-3** — the corporation (and, where required, the transferor) attaches a statement listing the date of transfer and the **aggregate FMV and basis** of the property transferred | This is where the appraisal number is used |
| QSBS | **IRC §1202** — if the company is a C-corp, gross assets ≤ $50M, and the stock is held 5 years, up to the statutory exclusion may apply | Preserve QSBS: keep C-corp status, avoid disqualifying redemptions, document issuance date |
| Small-business stock | **IRC §1244** — ordinary-loss treatment on qualifying stock | Secondary; confirm with CPA |

**So "putting $470,000 inside FIRME AI" in tax terms means:** report *FV $470,000 / basis $0-ish* on the §351
statement, and let the company carry Vincent's (≈ $0) basis. The value is documented; the basis is carried over.

### Accounting (US GAAP)

- A transfer of assets to a newly formed entity in exchange for equity is accounted for at **carryover basis**
  (ASC 845 / ASC 805-50), consistent with the tax result. For **self-developed** software/IP, those costs were
  generally **expensed** as incurred, so the contributed IP typically carries a **near-zero book basis**.
- **Internally generated intangibles are not capitalized** under US GAAP, so you generally **cannot** present a
  $470,000 "IP asset" on FIRME AI's balance sheet.
- The entry is roughly: **Dr** Intangible asset (carryover basis, often ≈ $0) → **Cr** Common stock at par + **Cr**
  Additional paid-in capital (the offsetting contributed-capital amount for financial-statement presentation).
- If you want the IP's **value** to appear in FIRME AI's financial story (diligence, fundraising), the correct
  vehicles are: the **§351 statement**, a **409A/valuation report**, or a **priced financing round** — not a book
  entry. Only a purchase from a third party, or a genuine business combination, produces a stepped-up asset.

> If you want a defensible dollar figure to place on the contribution, **commission an independent valuation of the
> contributed IP** (cost/reproduction approach). The repo's register scenario ($16.87M) is a **supply-side catalogue
> number**, and the $470k is an **internal equity FMV** — neither is a certified appraisal. A credentialed appraiser
> is what makes a number usable for tax, financing or diligence.

---

## 3. Company records and filings

| Area | Action |
|---|---|
| **SOS** | File the **Statement of Information** within 90 days of registration (then annually), listing correct directors/officers and the agent for service. |
| **IRS** | Obtain the corporation's **EIN**; file the first **Form 1120** (C-corp default) and attach the §351 statement. |
| **CA FTB** | Register with the FTB. California generally exempts a newly incorporated corporation from the **$800 minimum franchise tax for its first tax year**; it applies thereafter. Confirm current treatment with the FTB/CPA. |
| **Domains** | Change registrant to **FIRME AI CORPORATION** for `cainstudio.online`, `mcpgate.online` (+ subdomains), `clawx.click`. |
| **Accounts** | Move billing/ownership to the company: Vultr, **Stripe legal entity → FIRME AI CORPORATION + EIN**, GitHub org, package names (`cain-trust`, `cainstudio`), email, phone, social accounts. |
| **Copyright / LICENSE** | Update notices and the repository LICENSE to name **FIRME AI CORPORATION** (a root `NOTICE` file has been added). |
| **Trademarks** | Consider filing for CAIN, CAIN-42, CAIN Trust Fabric, MCPGate, ClawX, FIRME AI **in the company's name**. |
| **Patents** | Any provisional/non-provisional applications are filed **by** FIRME AI CORPORATION; inventors execute assignments **to** the company (PP-03 first, after a prior-art search). |
| **People** | Anyone other than Vincent who contributed code must sign a **Proprietary Information & Inventions Assignment (PIIA)** in favor of the company. |
| **IP register** | Add the contributed IP to the company's IP register and reference the assignment agreement + valuation as the supporting evidence. |

---

## 4. Checklist (in order)

- [ ] Confirm the California Articles were filed as **General Stock** and the entity number; download the stamped copy.
- [ ] Update `docs/legal/FIRME_AI_TECHNOLOGY_ASSIGNMENT_SCHEDULE.md`: **Delaware → California**; fill every `[BRACKET]`; complete the representations in §10.
- [ ] Sign the **Technology Assignment Agreement**.
- [ ] Adopt the **board resolution** accepting the contribution and fixing its value.
- [ ] Issue **founder shares**; update the **cap table**.
- [ ] File **§83(b)** within 30 days if the stock is restricted.
- [ ] Transfer **keys, domains and accounts**; rotate signing keys.
- [ ] Get the **EIN**; file the **Statement of Information** (≤ 90 days); register with the **FTB**.
- [ ] Attach the **§351 statement** to the first corporate return.
- [ ] Commission an **independent IP/valuation report** if you need a defensible number for tax, financing or diligence.

---

## 5. Honesty invariants

- The incorporation is **founder-attested**; this document does not verify it.
- $470,000 is an **internal appraisal-style equity FMV**, not a certified appraisal and not an IP-specific value.
- The register scenario ($16.87M) and the FMV ($0.59M, per `APPRAISAL_STYLE_VALUATION_2026-10-16.md`) are **two
  different, labelled numbers**; never merge them.
- Contributions of self-created IP carry **basis over**; they do not create a $470,000 balance-sheet asset.
- Not legal or tax advice — review with a startup attorney and a CPA.
