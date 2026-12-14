# Plans & Pricing

## Plan Overview

| Plan | Monthly | Yearly | Monthly Credits | Best For |
|------|---------|--------|----------------|----------|
| Trial | Free | - | 150 | New users (30-day trial) |
| Starter | $15/mo | $150/yr | 150 | Light usage, independent consultants |
| Basic | $50/mo | $500/yr | 500 | Individual RA professionals |
| Pro (individual) | $130/mo | $1,300/yr | 1,200 | One person, no team |

::: info Annual Discount
The table above is the shared cloud for individuals. Starter, Basic, and individual Pro can be billed monthly. Yearly billing equals 10 months of the monthly price. This discount does not apply to dedicated machines.
:::

The shared cloud serves individual accounts only (Trial, Starter, Basic, and individual Pro). Individual Pro can be monthly or yearly and has one account. New Pro team, Max, and CRO subscriptions are dedicated machines: one machine per customer, yearly contract only, no monthly billing, and not self-serve on the account page. Teams already on the shared cloud stay through the current term and renew onto a dedicated machine.

## Dedicated machines

A dedicated machine uses the same Qwen4-max as the shared cloud. Included credits and top-up prices match the former team plan. Bring-your-own model keys are not offered. Every row below is a one-year contract with no monthly option. Individual Pro's monthly price does not apply to these rows.

| Plan | Yearly | Seats | Monthly Credits | Concurrent generation |
|---|---:|---|---:|---|
| Pro team, minimum | ¥12,000 | 3 seats, up to 5. Year 1 includes 1 extra seat (4 total); seats 4–5 then bill at Starter ¥1,050/seat/year | 1,200 shared. Extra seats add no Credits | 1 at a time; others wait |
| **Pro team, standard** | **¥15,000** | Same | 1,200 | 4 at once |
| Max, minimum | ¥92,000 | 10 seats; more by written agreement (system cap 50) | 16,000 shared. Extra seats add no Credits | 2 at a time; others wait |
| **Max, standard** | **¥98,000** | Same | 16,000 | 10 at once |
| CRO | Same price as Max | Same as Max | 16,000 | Same as the Max size chosen, plus CRM |

Six or more seats require Max. A machine in mainland China uses the existing overseas hop for live foreign database lookups. A machine outside mainland China connects directly. The regulatory texts live on that machine.

## Feature Comparison

| Feature | Trial | Starter | Basic | Pro (individual) | Max (dedicated) | CRO (dedicated) |
|---------|:-----:|:-------:|:-----:|:---:|:---:|:---:|
| EU MDR Clinical Evaluation | v | v | v | v | v | v |
| Risk Management | v | v | v | v | v | v |
| Device Classification | v | v | v | v | v | v |
| Equivalent Device Research | v | v | v | v | v | v |
| Translation Tool | v | v | v | v | v | v |
| EUDAMED UDI | v | v | v | v | v | v |
| Knowledge Base | v | v | v | v | v | v |
| GSPR Compliance | - | - | - | v | v | v |
| PMS Plan | - | - | - | v | v | v |
| PMCF Plan | - | - | - | v | v | v |
| Clinical Evaluation Update | - | - | - | v | v | v |
| PMCF Evaluation Report | - | - | - | v | v | v |
| Periodic Safety Update Report | - | - | - | v | v | v |
| NMPA Registration | - | - | - | v | v | v |
| Team Accounts | - | - | - | No (teams are dedicated) | Dedicated | Dedicated |
| CRM Client Management | - | - | - | - | - | v |
| Custom Model Selection | - | - | - | - | v | - |
| Two-Factor Auth (2FA) | - | Required | Required | Required | Required | Required |

::: tip CRO
CRO is a dedicated machine with the same features as Max, plus CRM. The shared cloud does not open new CRO teams.

Already have an Assistant account, or applying for CRM portal access? Read [Assistant vs CRM](./crm-and-assistant) so you do not confuse portal collaboration with Assistant plans / Credits.
:::

## Credits

Reguverse uses **Credits** to measure AI service usage. 1 Credit is approximately equivalent to $0.10 USD. Consumption depends on content complexity and length.

**Credit usage follows Qwen model pricing.** The service uses the latest stable Qwen model; a model upgrade may consume more credits for the same task. Figures below are estimates under the current meter; the Account page balance is authoritative.

### Typical Usage

| Operation | Approx. Consumption |
|-----------|-------------------|
| Clinical evaluation single step | 3 - 14 Credits |
| Complete clinical evaluation (10 steps, ~200 articles) | 55 - 140 Credits |
| Complete clinical evaluation (10 steps, 500+ articles) | 280 - 560 Credits |
| Document generation -- single document (CEP or CER) | 30 - 55 Credits |
| Document generation -- DCR | 7 - 14 Credits |
| Document generation -- full set (CEP + CER + DCR) | 65 - 125 Credits |
| GSPR compliance check (complete) | 20 - 55 Credits |
| Technical documentation gap analysis | Varies with file count and chapter scope; a large TD can reach several hundred Credits |
| AI tool single invocation | 1 - 6 Credits |

::: warning Impact of Literature Volume on Credit Consumption
In clinical evaluation, **Literature Screening (Step 4)** and **Full-text Appraisal (Step 7)** require the AI to analyze each article individually. These are the most credit-intensive steps, and the number of articles directly determines total consumption.

The "Total Evaluation" column below includes all 10 steps **+ full document generation (CEP + CER + DCR)**:

| Article Count | Est. Step 4 Consumption | Est. Total Evaluation (incl. docs) | Recommended Plan |
|--------------|------------------------|-----------------------------------|-----------------|
| ~50 articles | 15 - 30 Credits | 105 - 210 Credits | Starter / Basic |
| ~200 articles | 55 - 110 Credits | 180 - 335 Credits | Basic / Pro |
| ~500 articles | 140 - 280 Credits | 350 - 615 Credits | Pro |
| 800+ articles | 280 - 560 Credits | 560 - 965 Credits | Individual Pro, or dedicated Max |

**Even if you manually write the search strategy (Step 3), Step 4 literature screening still requires the AI to process each article individually**, so more uploaded articles mean higher consumption. For large literature sets, consider pre-screening articles before uploading to optimize costs.
:::

::: info
Actual consumption depends on input content length and complexity. Above values are estimates only.
:::

### Credit Top-up

Individual plans and dedicated machines can both buy extra Credits. The Pro rate applies to individual Pro and to the Pro team. The Max and CRO rates apply only to those dedicated machines:

| Plan | Price (per 20 Credits) |
|------|----------------------|
| Starter / Basic | $9 |
| Pro | $8 |
| Max | $7 |
| CRO | $5 |

Top-up Credits do not expire and carry over across billing periods.

### Bulk top-up packs (all paid plans)

Small packs (20 Credits) still use the per-plan rates above. Bulk packs use one rate for individual plans and dedicated machines, about **¥1.30 / Credit** (USD $0.186 at 1:7). That is cheaper than the small pack and still higher than the per-Credit price inside an annual plan. It covers a short burst of extra usage. It does not replace renewal, and it does not replace moving from individual Pro to a dedicated machine.

| Pack | USD | Approx. CNY | Unit rate |
|------|----:|------------:|----------:|
| **500 Credits** | $93 | ¥651 | ¥1.30 / Credit |
| **1,000 Credits** | $186 | ¥1,302 | ¥1.30 / Credit |
| **2,000 Credits** | $372 | ¥2,604 | ¥1.30 / Credit |

### Translation Credits

Translation tool uses a **separate billing** system, independent from monthly AI Credits:

| Billing | Price |
|---------|-------|
| Translation top-up | $70 / million tokens |

Translation usage is not deducted from monthly Credits. Separate translation credits must be purchased.

## One trial only

Each email and phone number has one 30-day free trial (150 Credits). After the account is deleted, a new trial cannot be registered. Choosing Enterprise and still selecting Free Trial also shows that the free trial has already been used.

While a trial account still exists, individual plans are still paid on the Account page. New team subscriptions are not opened there; they are a one-year dedicated contract. Someone who has already used the trial can join a dedicated team with that machine's invitation. If the account has been deleted, open the new account with that machine's invitation code. These paths do not issue another personal trial allowance.

See [Trial and enterprise signup](./trial-enterprise) for the full steps.

## FAQ

### I deleted a trial account, or I cannot find payment after enterprise verification was approved. What should I do?

See [Trial and enterprise signup](./trial-enterprise).

### What happens when Credits run out?

You can purchase top-up Credits at any time. Top-up Credits don't expire.

### Can I upgrade or downgrade?

Monthly billing exists only for individual plans on the shared cloud (Starter, Basic, and individual Pro). Dedicated machines have no monthly price.

**Individual monthly upgrades**: You can activate immediately or at the end of the current billing period.
- **Activate immediately**: The new plan takes effect right away. The current month's credits reset to the new plan's allocation. Top-up credits carry over.
- **At period end** (default): The new plan activates when the current billing period expires.

**Individual annual upgrades**: Moving to a higher individual plan on the shared cloud takes effect at the end of the current annual period.

**Moving to a dedicated machine**: That is a separate one-year contract. A monthly or individual annual plan is not converted into a team plan on the Account page. A dedicated year cannot be switched back to monthly billing during the term.

**Early renewal (same individual annual plan)**: You can pay the next year's fee for the same individual plan before expiry. After payment, one year of plan Credits is added on top of the remaining balance (unused plan Credits are not forfeited), and the expiry date is extended by twelve months from the original end date. Each account may prepay at most one billing year; if more than twelve months remain, wait until remaining time is under twelve months. Early renewal is not an upgrade.

**Renewals at expiry**: If you do not renew early, the same individual plan takes effect when the current period expires. A dedicated machine renews for another year and is not offered monthly.

**Individual downgrades**: Monthly or yearly, a downgrade takes effect at the end of the current billing period.

### Can I get a refund?

Individual monthly and yearly fees are not refunded once paid. An individual plan can move to a higher individual plan on the shared cloud. A dedicated yearly fee is not refunded once paid, and the year cannot be changed to monthly billing.

### How do team accounts work?

Individual Pro on the shared cloud can be monthly or yearly and has no team. Pro team, Max, and CRO are yearly contracts only. See [Dedicated machines](#dedicated-machines). Members share that machine's Credits. Extra seats do not add Credits.

### Are Assistant and CRM two products? How are Credits billed?

Different purpose, same AI: Assistant is the documentation tool; CRM is the CRO client portal and operations platform (it calls the same Assistant API). Requesting portal access is not a separate Assistant purchase; Credits still bill to the account that initiates the AI call. See [Assistant vs CRM](./crm-and-assistant).

## Next Steps

- [Create EU MDR Project](./eu-create-project) -- Start using core features
- [Assistant vs CRM](./crm-and-assistant) -- Read before applying for portal access if you already have an account
