# UAT Test Plan

Write one plan per product per UAT round. Testers are the business users we want to adopt the product, so the plan checks what they will rely on: can they answer real business questions with the data, and do they trust the answers?

Write tests as business scenarios, not technical checks. "Can you find the 10 largest holders of QQQ last quarter?" is a UAT test. "Row counts match the source" is engineering QA and belongs to the build team.

## Inputs

Use the same inputs as the user guide: the product canvas, the use cases, and Databricks. Also get:

- The previous round's plan and results, if there was one
- What changed since the last round (new tables, fixes, new Genie space)
- Who is testing, and their roles

## Plan sections

1. **Round summary.** Product, round number, dates, and the goal of this round in one sentence (e.g. "Confirm ETF teams can answer top-holder questions in Genie").
2. **What's new this round.** Changes since the last round, and which earlier issues are now fixed and need retesting.
3. **Who tests what.** Each tester role and which scenarios apply to them.
4. **Test scenarios.** 5–10 per round. Each one has:
   - **Business question**: what the tester is trying to find out, taken from the use cases
   - **Where to start**: Genie, dashboard or table, with the link
   - **What good looks like**: the expected result, and how the tester can tell it's right (e.g. a known holder they'd expect to see, or a total that should match a public figure)
   - **Result**: pass / fail / unsure, plus notes
5. **Known issues and out of scope.** What testers shouldn't log again, and what this round doesn't cover.
6. **How to give feedback.** Same as the data menu.
7. **Exit criteria.** What has to be true to finish this round, e.g. all priority scenarios pass and no open issue blocks a core use case.

## Rules

- Ground every expected result in Databricks. If connected, run the query or Genie question yourself and record the expected answer. Never write an expected result you haven't checked; put it under "To confirm" instead.
- Carry forward every open issue from the last round, either as a retest or as a known issue.
- Each scenario should take a tester no more than 10 minutes.
- All products use the same plan sections. Changes follow the shared-template rule in SKILL.md.
