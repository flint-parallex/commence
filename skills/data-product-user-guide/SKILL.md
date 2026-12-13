---
name: data-product-user-guide
description: Write or review a customer-facing user guide for an internal data product (e.g. 13F) that goes to Confluence and the product catalog app. Use for drafting, rewriting or reviewing a data product page, or for changing the shared user guide template.
---

# Data Product User Guide

The reader is an internal colleague browsing our catalog. Access is free. The page has one job: help them see what the product can do for them, then get them into Databricks to explore it.

Write for that reader, not for the team that built the data. If a sentence only helps an engineer, it belongs in Databricks, not on this page.

## What this skill makes

- **User guide**: the product page in the catalog. Covered below.
- **Data menu**: the side menu shown in the app while a product is in UAT. Written once and updated when the product changes. Read `references/data-menu.md`.
- **UAT test plan**: one per product per UAT round. Read `references/uat-test-plan.md`.

All three use the same inputs, accuracy rule and shared-template rule below, and they're written in the same voice: what the reader gets out of the product, not how it was built.

For all three, read `references/presentation.md` before formatting the page. It covers layout, color and how to lead the reader's eye to the Databricks call to action.

## Gather inputs first

The page should be about the business, and everything it says should be true. Before writing, collect:

1. **Product canvas.** Ask for it, or look for it in Notion/Confluence. Use it for the product's purpose, target users, use cases and value. If there isn't one (common for a net-new product), draft a short canvas from the source spec and business research below: who it's for, what decisions it supports, what's in it, why it matters. Show it to the user to confirm before writing the page.
2. **Business research.** Search the web for how the industry uses this kind of data (e.g. how asset managers and ETF teams use 13F) and what similar vendor products offer. Use this to sharpen the use cases and wording, not to make claims about our data.
3. **Source spec.** For data from an outside source such as the SEC, read the official spec: the form instructions (e.g. Schedule 13D/13G) and the EDGAR technical specs. Use it for what the raw data contains: who files, which fields, when and why a filing is triggered, how often. Label anything from it as describing the data *as filed, before our business rules*, so readers don't take it for the cleaned product.
4. **Databricks.** If a Databricks connection is available, use it to ground the page in the real data:
   - Read table and column descriptions in Unity Catalog to name the entities and how they join.
   - Check coverage (date range, number of filers or securities) and refresh schedule with light queries.
   - Find the Genie space, dashboard and table URLs, and confirm each one exists.
   - Where possible, run the example Genie questions so the page only suggests ones that work.
   If there's no connection, ask the product team for these facts and links. For a net-new product with no tables yet, leave out what doesn't exist; "Start exploring" can wait until something is live.

Accuracy rule: every claim about *our* product must trace back to the confirmed canvas, the source spec, the product team or Databricks. Industry research can explain why something matters, but it can't describe what we have. List anything you couldn't verify at the end of the draft, under "To confirm."

## What the reader should walk away knowing

These five points are the page. Use them as the sections, in this order.

1. **What this is and why it matters.** 2–3 sentences: the business question it answers and who it's for. No build or pipeline details.
2. **What you can do with it.** 3–5 use cases, each written as a question the reader could answer ("Which institutions added to their position in X last quarter?"), with a line on who would ask it.
3. **What we have.** The things the data describes (e.g. filers, filings, holdings, securities), one line each, plus a sentence on how they connect and the coverage. Describe entities, not tables.
4. **Good to know.** At most 3 caveats, and only ones that would change how someone uses the data (e.g. 13F is filed up to 45 days after quarter end). Everything else lives in Databricks.
5. **Start exploring in Databricks.** The main call to action. List every entry point that exists:
   - **Ask Genie**: link to the Genie space, plus 2–3 tested example questions to paste in
   - **Dashboard**: link and one line on what it shows
   - **Tables**: link to each key table in Unity Catalog, one line each
   - **Owner / help**: team and channel
   Leave out any entry point that doesn't exist yet. Don't add placeholders.

## Writing rules

- Plain language, short sentences. Explain every acronym the first time it appears.
- Aim for a page someone can read in 2 minutes. If a section runs long, move the detail to Databricks.
- Use the real names of tables, Genie spaces and dashboards. Never make up a link, table name or number.
- Write the content first, then put it into the shared Confluence template. The template sets the format, not what the page says.

## The template is shared

Every data product page uses the same template, so the catalog app shows them all the same way.

- Ask for the current template, or find it in Confluence/Notion, before drafting. If none exists, recommend one based on the five points above and present it as a proposal.
- If a product seems to need something the template lacks (a new section, a renamed heading, a different order), don't change that one page. Propose the template change separately and explain why it would help every product, not just this one.
- Any template change applies to all data products. List each existing product page that would need updating, and get the user's confirmation before applying it. Never leave one product out of step with the others.

## Reviewing a page

Read the page as a new colleague who has never heard of the product. Then report:

1. **The 2-minute test.** Could they answer each of the five points? Mark each yes / partly / no and give one reason.
2. **Would they click through?** Is Databricks/Genie the obvious next step, with working links and example questions? This matters most.
3. **Accuracy.** Flag any product claim not backed by the canvas, source spec, product team or Databricks. If Databricks is connected, check coverage, names and links against it.
4. **Template fit.** Does the page follow the shared template? If not, either bring it back in line or propose a template change for all products.
5. **Presentation.** Use the review checks in `references/presentation.md`: does the eye land on the value first and end on Start exploring?
6. **What to cut or move.** Sentences that serve builders, not customers, and whether each should be cut or moved to Databricks.
7. **Top 3 fixes**, in priority order, with suggested rewrites.

Keep the review shorter than the page.

## Example (13F, abbreviated)

> **What this is:** Quarterly holdings reported by large US investment managers, cleaned so you can see who owns what and how that changes over time.
>
> **What you can do:** "Who are the top institutional holders of QQQ, and who added last quarter?" (ETF product teams)
>
> **Start exploring:** Ask Genie: *"Show the 10 largest holders of AAPL as of last quarter."*
