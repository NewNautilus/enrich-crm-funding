[Enrich CRM Funding](https://apify.com/enrich-crm/enrich-crm-funding?fpr=data)

# 💰 Enrich-CRM — Company Financial Data

**Get funding rounds, investors, total raised, revenue estimates, and financial stage for any company.**

Powered by [Enrich-CRM](https://enrich-crm.com) · Real-time data · No cached profiles · <1s response · GDPR compliant · EU servers

---

## What does this Actor do?

Retrieve financial intelligence for any company: funding stage, total funding raised, last funding date and amount, investor list, annual revenue estimate, and IPO data. Supports domain, SIREN/SIRET, company name, and LinkedIn URL as identifiers.

## Use cases

- Prioritize outreach to recently funded companies
- Filter prospects by funding stage (Seed / Series A / Series B…)
- Build pre-call briefs with revenue and investor data

---

## Input parameters

> **Waterfall logic:** provide more identifiers to increase accuracy. The API tries them in order until a confident match is found.

| Parameter | Description | Example |
| --- | --- | --- |
| `apiId` | *(Optional)* Your Enrich-CRM API key. Leave empty to use the built-in key (Apify fees apply). | `YOUR_KEY` |
| `items` | *(Optional)* JSON array for batch mode — see below. | `[{"email": "..."}]` |
| `domain` | Company domain. **Primary identifier.** | `hubspot.com` |
| `companyName` | Legal company name. | `HubSpot` |
| `siren` | 9-digit French SIREN number. | `919502758` |
| `siret` | 14-digit French SIRET number. | `91950275800016` |
| `companyLinkedinUrl` | Company LinkedIn page URL. | `https://www.linkedin.com/company/hubspot/` |
| `companyLinkedinSalesNavUrl` | Company Sales Navigator URL. | `https://www.linkedin.com/sales/company/68529` |
| `companyLinkedinId` | Numerical LinkedIn company ID. | `68529` |
| `companyLinkedinSalesNavId` | Numerical Sales Navigator company ID. | `68529` |

### Single-item example

```
{
  "domain": "notion.so"
}
```

### Batch mode example

Pass an `items` array to enrich multiple records in one run:

```
{
  "items": [
    {
      "domain": "notion.so"
    },
    {
      "domain": "notion.so"
    }
  ]
}
```

Results are saved to the Actor's default dataset — one row per input item.

---

## Response fields

| Field | Type | Description |
| --- | --- | --- |
| `_success` | boolean | `true` if a result was found |
| `_input` | object | The input parameters sent for this item |
| `fundingStage` | string | Latest funding stage (Seed, Series A, Series B, Series C, IPO…) |
| `totalFunding` | integer | Total funding raised in USD |
| `lastFundingDate` | string | Date of the most recent funding round (ISO 8601) |
| `lastFundingAmount` | integer | Amount raised in the last round (USD) |
| `lastFundingType` | string | Type of last round (Venture, PE, Debt…) |
| `investors` | array | List of known investors |
| `annualRevenueEstimate` | string | Estimated annual revenue range |
| `ipoDate` | string | IPO date if the company is public |
| `stockSymbol` | string | Stock ticker symbol |

---

## Pricing

| Model | Cost |
| --- | --- |
| First 10 calls per actor | **Free** — no credit card required |
| Additional results | **$0.03 per result** (charged only when data is found) |
| Bring Your Own Key (BYOK) | Provide your `apiId` → billed directly by Enrich-CRM (1 credit = 1 result found) |

> A "result" means the API returned a non-empty profile. If no data is found for an input, no credit or Apify charge applies.

---

## All Enrich-CRM Actors

- [👤 Enrich-CRM — Enrich Contact](https://apify.com/sylvain-enrich-crm/enrich-crm-enrich-contact)
- [🔍 Enrich-CRM — Reverse Email](https://apify.com/sylvain-enrich-crm/enrich-crm-reverse-email)
- [✉️ Enrich-CRM — Find Email](https://apify.com/sylvain-enrich-crm/enrich-crm-find-email)
- [🏢 Enrich-CRM — Company Firmographic](https://apify.com/sylvain-enrich-crm/enrich-crm-firmographic)
- [💰 Enrich-CRM — Company Financial Data](https://apify.com/sylvain-enrich-crm/enrich-crm-funding)
- [🇫🇷 Enrich-CRM — French SIREN Number Finder](https://apify.com/sylvain-enrich-crm/enrich-crm-siren-finder)
- [📋 Enrich-CRM — French SIRENE Data](https://apify.com/sylvain-enrich-crm/enrich-crm-french-siren)
- [🛠 Enrich-CRM — Website Tech Stack](https://apify.com/sylvain-enrich-crm/enrich-crm-tech-stack)
- [📊 Enrich-CRM — Monthly Website Traffic](https://apify.com/sylvain-enrich-crm/enrich-crm-website-traffic)
- [🌐 Enrich-CRM — Homepage Content](https://apify.com/sylvain-enrich-crm/enrich-crm-homepage-content)

---

## Links

- [Enrich-CRM website](https://enrich-crm.com)
- [API documentation](https://enrich-crm.readme.io/reference/enrichcontactv4)
- [Get a free API key](https://app.enrich-crm.com)