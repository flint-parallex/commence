# Presentation: Layout, Color and Flow

Good content still loses readers if it looks like a wall of text. Every page should guide the eye along one path: **why it matters → what you can do → what's inside → go explore in Databricks.** Each section should make the reader want to look at the next one, and the Databricks call to action should be the most visible thing on the page.

## Check what the app can show

Pages are written in Confluence and then shown in the catalog app. Before using a formatting element (panels, status labels, columns, buttons, expand sections), confirm the app displays it. Check an existing product page in the app, or ask. Use only elements that display correctly. The shared template should define which ones are allowed.

## Page layout (user guide)

1. **Header.** Product name, a one-line value statement in larger or bold text, and a status label (e.g. *Production* or *In UAT – Round 2*).
2. **Key facts strip.** 3–4 short facts side by side: coverage, refresh schedule, owner, and a link to the Genie space. A reader gets the basics without reading further.
3. **Use cases as cards.** 2–3 per row. Each card has the question in bold and the role that would ask it underneath. This is the most engaging part of the page, so it comes right after the header.
4. **What we have.** A row of short entity cards, or a simple diagram showing how filers, filings, holdings and securities connect. Avoid long tables.
5. **Good to know.** One caution panel holding at most 3 bullets.
6. **Start exploring.** A distinct action panel with clear buttons or bold links: *Ask Genie*, *Open dashboard*, *Browse tables*. Put the example Genie questions in copyable boxes. Nothing else on the page should compete with this panel.

## Color

Color should tell the reader something, never just decorate. Use the same few colors on every product page:

- **Blue:** information and actions (the Start exploring panel, links)
- **Green:** good status (Production, passed tests)
- **Yellow:** caution (Good to know, known issues)
- **Red:** only for something that blocks use, such as a failed test or an outage

At most one colored panel per section. Keep text readable against its background. The palette belongs to the shared template, so every product uses the same one.

## Easy to scan

- Write headings as outcomes or reader questions ("What you can do with it"), not system terms.
- Start bullets with a bold phrase so readers can skim the bold text alone.
- Keep paragraphs to 3 lines or fewer and leave white space between sections.
- If the template uses icons, use one per section heading and keep them the same across products.
- Put detail that only some readers need in an expand section rather than cutting it.

## UAT pages

- **Data menu.** It's a narrow side panel, so use one column. Show the round status label and dates at the top, then a prominent *Start testing* button linking to the test plan, then the Databricks links.
- **Test plan.** Show scenarios as a checklist or a compact table with a status label per scenario (Not started / Pass / Fail / Unsure), so testers and the product team can see progress at a glance.

## Reviewing presentation

Look at the page as displayed in the app, or imagine it if you can't. Check that:

- the eye lands first on the value statement and ends on the Start exploring panel
- each section has one clear focal point
- color always means the same thing and is never just decoration
- nothing is used that the app can't display
