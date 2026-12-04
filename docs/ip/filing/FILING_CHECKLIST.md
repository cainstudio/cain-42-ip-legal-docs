# How to file the FIRME AI provisional patent applications (CONFIDENTIAL)

**Prepared 2026-10-06.** This is not legal advice, and nothing has been filed yet. Only you, the inventor, can file. Check every fee and form on uspto.gov on the day you file, because they change.

## Order

| # | Application | Packet | Why this order |
|---|---|---|---|
| 1 | **PP-03 GOV-IR programmable governance** | `PP-03/PP-03_specification.pdf` + `PP-03/PP-03_drawings.pdf` | Only its name has been published, so **foreign rights may still be available**. File it first, and do not publish anything more about it until it is filed. |
| 2 | PP-01 quorum-committed authorization snapshots | `PP-01/` | US deadline: about 2027-09-29 (one year after the first public description). |
| 3 | PP-02 mission goal-attenuation lattice | `PP-02/` | US deadline: about 2027-10-05. |
| 4 | PP-04 quorum-authorized kernel execution | `PP-04/` | US deadline: about 2027-10-05. Foreign rights are probably already lost. |

## Before you file (one time)

1. **Create a USPTO.gov account** at https://account.uspto.gov and sign in to **Patent Center** (https://patentcenter.uspto.gov). The USPTO may ask you to verify your identity, either online with ID.me or on paper; allow a day or two for this.
2. **Check that you qualify as a micro entity.** This is the cheapest fee rate. You usually qualify on income if all of these are true:
   - your gross income in the previous calendar year was **at or below the maximum qualifying gross income** — **$262,380** for the period beginning 2026-09-15 (it changes each September; verify on the "Micro entity status" page);
   - you have been named as inventor on **no more than 5** earlier US non-provisional applications (provisional applications do **not** count toward this limit);
   - you have not assigned, and are not obliged to assign, the invention to a company over that income limit. FIRME AI has no revenue, so this is fine.
   If you qualify, fill in form **PTO/SB/15A** (Certification of Micro Entity Status, gross income basis).
3. **Have a payment method ready.** At micro-entity rates the provisional filing fee is **$65** per application (37 CFR 1.16(d): $325 large, $130 small, **$65 micro**). Four applications cost **$260** in total. There is **no** non-electronic filing fee for provisionals, and filing through Patent Center adds no fee. Verify the amounts on the USPTO fee schedule on the day you file.

## Filing PP-03 (repeat for the others)

1. In Patent Center, choose **New submission → Utility → Provisional**. File as an individual inventor (pro se).
2. **Title:** "Byzantine-replicated programmable governance of autonomous software agents with replica-executed static safety analysis"
3. **Inventor:** your full legal name, city, state and country of residence, and mailing address.
4. **Applicant:** yourself. FIRME AI is not incorporated yet, so it cannot be the applicant today. After incorporation you assign the application to FIRME AI (see "After filing").
5. **Cover sheet:** Patent Center collects the cover-sheet data on screen. You can also upload form **PTO/SB/16** (Provisional Application Cover Sheet).
6. **Upload:**
   - `PP-03_specification.pdf` as document type **Specification**. It contains the description, claims and abstract. A provisional application does not need claims, but they are included because they help.
   - `PP-03_drawings.pdf` as document type **Drawings-only black and white line drawings**.
   - `PTO/SB/15A` if you are claiming micro-entity status.
7. **Entity status:** choose micro (or small if you do not qualify for micro), then pay.
8. **Save the filing receipt.** It shows the **application number and filing date**, and the filing date is your priority date. Send the receipt to yourself by email, and keep a copy in `docs/ip/filing/RECEIPTS/`, which is not published on the sites.

## After filing

- **Your product may now be marked "patent pending"** for that invention. Do not call it "patented".
- **You have 12 months to file a non-provisional application** (or a PCT application, for foreign rights) that claims the provisional. If you miss this, the priority date is lost. Put the deadline in your calendar.
- **Assign the application to FIRME AI after incorporation.** This is done with a signed assignment recorded at **USPTO Assignment Center**. Buyers and investors check this record.
- **Update the sites only after the filing receipt exists.** At that point the inventions page and the IP value table can say "provisional filed" instead of "patent candidate". That is a real, evidenced change, and it is what moves each row toward its maximum value.

## Free and low-cost help (a review before filing is worth it)

- **USPTO Patent Pro Bono Program.** It matches inventors whose income is under a set limit with volunteer patent attorneys at no charge. Search "USPTO Patent Pro Bono Program", then apply through your regional program.
- **USPTO Law School Clinic Certification Program.** Supervised law students prepare and file applications for free.
- **USPTO Pro Se Assistance Center.** It helps people filing without a lawyer with procedural questions.

A short attorney review is most valuable for the **claims** and the **non-provisional application** due within 12 months. The provisional itself mainly needs to describe the invention fully, which these packets aim to do.

## What these packets are, and are not

- They were written from the actual code and test results (PP-03: `cain/govfabric/`, 159/159 tests passing on 2026-10-06).
- They are **not reviewed by a patent professional**. The claims are a starting point for an attorney, not a final form.
- **A provisional application is not published.** Filing does not reveal the trade secrets in the specification unless a later non-provisional application publishes. Keep the packets private (`docs/ip/` is never served on the sites).
