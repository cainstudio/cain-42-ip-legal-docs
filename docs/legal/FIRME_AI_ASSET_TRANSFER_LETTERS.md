# FIRME AI CORPORATION — Asset Transfer Letters & Account-Action Tracker

Ready-to-send templates to move domains, accounts and packages from **Vincent Noriega (individually)** to
**FIRME AI CORPORATION**, a California corporation (SOS document/payment No. B20260464845), per the Technology
Assignment Agreement. Fill the `[BRACKETS]`. **Never put passwords, private keys or API secrets in these letters** —
move those through the provider's secure transfer flow and **rotate** them after the change.

---

## A. Domain registrant / registrant-organization change

**Registrar:** [REGISTRAR] · **Domains:** cainstudio.online, mcpgate.online (+ subdomains), clawx.click

> Subject: Transfer of registrant to a corporation
>
> To [REGISTRAR] Support:
> I am the registrant of the domain(s) listed below and wish to change the registrant/registrant-organization from
> **Vincent Noriega** to **FIRME AI CORPORATION, a California corporation** (SOS document/payment No. B20260464845).
>
> Domains: [LIST]
> Current registrant: Vincent Noriega · Account: [ACCOUNT EMAIL/ID]
> New registrant: FIRME AI CORPORATION · Contact: [NAME, TITLE, EMAIL, PHONE]
>
> I confirm I am authorized to make this change. Please send the required authorization/consent process.
> Vincent Noriega, for FIRME AI CORPORATION

**Tracker:** ☐ initiate ☐ registrar approval ☐ registrant updated ☐ WHOIS confirms "FIRME AI CORPORATION"

## B. GitHub organization (github.com/Cain-Studio)

> Subject: Transfer organization ownership to FIRME AI CORPORATION
> Transfer ownership of the organization **[ORG]** to [NEW OWNER ACCOUNT/EMAIL], representing FIRME AI CORPORATION.
> Move billing to the Company. [OWNER] · Date ____

**Tracker:** ☐ owner transferred ☐ billing updated ☐ repo licenses/notices updated to FIRME AI CORPORATION

## C. Stripe (payments)

> Subject: Change legal entity on my Stripe account
> Change the account's legal entity from **Vincent Noriega (individual)** to **FIRME AI CORPORATION**, California
> corporation, EIN **[EIN]**, with the Company's bank account and officers. [ACCOUNT ID]

**Tracker:** ☐ entity changed ☐ EIN added ☐ bank updated ☐ tax forms re-issued

## D. Vultr (servers: 45.76.60.231 atl, 45.76.169.191 lax, 207.246.66.130, 149.28.193.50 sjc)

> Subject: Transfer account/billing to FIRME AI CORPORATION
> Transfer the account [ACCOUNT EMAIL/ID] and its servers to **FIRME AI CORPORATION**. Move billing to the Company
> card and change the account owner to [EMAIL].

**Tracker:** ☐ billing moved ☐ owner changed ☐ server access re-issued with Company keys

## E. Package names

- **PyPI:** `cain-trust`, `cainstudio` — ☐ add FIRME AI CORPORATION as owner/maintainer
- **npm:** [npm names] — ☐ transfer org/package ownership to the Company

## F. Email, phone and social

| Asset | Action | ☐ |
|---|---|---|
| security@, support@ cainstudio.online | Move to Company mail provider | ☐ |
| Phone 1-844-CAIN420 (+1-844-224-6420) | Change account holder to Company | ☐ |
| X @CAINSTUDIO1 | Convert to / set Company account | ☐ |
| Facebook 61593047283867 | Change page owner to Company | ☐ |
| Discord discord.gg/ybTVDZHhv | Transfer server ownership to Company | ☐ |

## G. Cryptographic keys and credentials (do this last, and privately)

1. Generate **new** signing keys and credentials owned/controlled by the Company.
2. Rotate: decision-record signing key, claims-registry key, PBFT replica Ed25519 keys, `/.well-known/cain-keys.json`.
3. Revoke the founder-held keys; publish the new public key set.
4. Store the private keys in the Company's secret store / HSM under [OWNER EMAIL].

**Tracker:** ☐ new keys generated ☐ rotated ☐ old keys revoked ☐ public key set published

---

**Evidence to retain:** completed letters, provider confirmations, updated WHOIS, and a screenshot of each completed
account action. Attach to `docs/legal/FIRME_AI_IP_ASSIGNMENT_REGISTER.md` evidence.

*Templates only — not legal advice.*
