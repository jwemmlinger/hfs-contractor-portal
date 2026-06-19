# HFS Contractor Referral Portal

A mobile-first **contractor partner portal** for **HFS Alternative Lending**, built as a single self-contained Salesforce **Visualforce page**. It replicates an Experience Cloud partner portal experience and is designed for a pool builder or home remodeler standing in a backyard with a homeowner — clean, fast, and fully responsive on phone, tablet, and desktop.

This is a demo/prototype: all data is client-side mock data (no Apex, no external libraries), so it deploys cleanly to any org and renders identically everywhere.

## Features

- **Branded login screen** — Salesforce-blue gradient with the HFS logo; logging in transitions into the portal (and back out via Log Out).
- **Welcome header & metrics grid** — Active Referrals, Funded This Month, Avg Approval Time, and Conversion Rate.
- **Big green CTA** — `+ Submit New Homeowner Referral`.
- **Backyard intake form** — Slide-up modal capturing Customer Name, Email, Phone, Project Type, Estimated Cost, and self-reported Credit Score Range. Submitting drops a new card into the pipeline with a **Submitted** badge and fires a routing toast.
- **Active referral pipeline** — Clickable cards (Homeowner, Project, Funding Amount, Days Active, Status). Click any card to open a **detail view** with contact info, the assigned Loan Specialist, and a **Notes & Activity timeline**. You can add your own notes inline.
- **Quick estimator** — Live slider ($10K–$150K) computing an estimated monthly payment at 8% APR over 10 years, so contractors can sell on monthly value.

### Real-time status badges

| Status | Meaning |
| --- | --- |
| `Submitted` (blue) | Lead hit Salesforce and was assigned to a Loan Specialist |
| `Pre-Qualified` (purple) | Soft credit check passed |
| `Document Review` (orange) | LO is collecting income docs via SMS |
| `Sent to Lender` (yellow) | Packaged and shipped to a direct credit union |
| `Funded` (green) | Money disbursed to contractor/homeowner |
| `Stalled` (red) | No borrower activity — needs follow-up |

## Design

- **Look & feel:** Salesforce Lightning / SLDS — real **Salesforce Sans** fonts (bundled as static resources), Lightning blue palette, SLDS-style cards, inputs, and badges.
- **Mobile-first:** Single column on phones; 4-up metrics and a two-column layout on tablet/desktop.

## Project structure

```
force-app/main/default/
├── pages/
│   ├── ContractorPortal.page            # the entire portal (HTML + CSS + JS)
│   └── ContractorPortal.page-meta.xml
└── staticresources/
    ├── HFSLogo.(png|resource-meta.xml)  # company logo
    └── SalesforceSans{Light,Regular,Bold}.(ttf|resource-meta.xml)
```

## Deploy

Requires the [Salesforce CLI](https://developer.salesforce.com/tools/salesforcecli).

```bash
# Authorize your org (once)
sf org login web --alias my-org

# Deploy
sf project deploy start --source-dir force-app --target-org my-org

# Open the page
sf org open --target-org my-org --path /apex/ContractorPortal
```

## Demo narrative

The portal is the contractor-facing front door of the HFS lending flow. The moment a contractor hits **Submit Application**, the referral lands in Salesforce, **Omni-Channel Routing** hands it to a Loan Specialist, and **Sales Engagement** can fire an automated SMS back to the homeowner — giving partners the white-glove, real-time visibility that keeps referral relationships strong.

> Prototype note: the intake form currently updates client-side state. To make submissions create real `Lead` records, wire the form to an Apex `@RemoteAction`/REST controller.
