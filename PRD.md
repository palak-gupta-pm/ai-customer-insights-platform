# PRD: AI-Powered Customer Insights Platform

**Author:** Palak Gupta, Associate Product Manager
**Type:** Self-initiated product case study, December 2026
**Status:** Concept + working demo. Not a live product; no real users, no real data.
**Demo:** [`index.html`](index.html) (12 sample accounts, sample data)

## About this document

I wrote this PRD as a case study to practise product thinking on a problem I
find real: enterprise teams noticing churn too late. Everything below is my
proposed design for a hypothetical v1. Metrics are definitions and targets I
would judge a v1 against — they are not results, because nothing here has been
built for real users yet. Where I state an assumption, I say so.

## Problem

Enterprise teams often learn a customer is leaving only when the cancellation
email arrives. The warning signs were usually there earlier: usage falling for
weeks, more support tickets, the main user inside the customer company stopped
logging in. The problem is that these signs sit in different tools, and nobody
has time to check all of them every Monday morning.

My assumption is that customer success managers (CSMs) spend time stitching
reports together instead of talking to customers, and that expansion chances
are found late because nobody notices two departments have hit their seat
limits. I would validate this assumption with CSM interviews before building
anything (see "How I would test this").

In one line: one place that reads these signals, ranks accounts that need
attention, and explains why.

## Users (proposed)

Main user: **customer success manager**. Her Monday question is simple: "Who do
I call first, and what do I say?" I would judge v1 against that question.

Other users, in priority order:

- **Product managers** — sentiment and adoption by segment, so roadmap
  decisions use customer evidence, not the loudest recent call.
- **Support leads** — see when high ticket load from one account is really a
  product problem.
- **Account owners** — two lists: renewals that look weak, and accounts ready
  to expand.

## What "AI" would mean in this product

Predictive scoring, not generative AI. A model would estimate churn
probability for each account from behaviour signals: usage change, ticket
load, payment behaviour, and whether the main user still logs in. Simple rules
would then rank insights and cap alert volume. The product value is not
complex maths. It is checking every account, every day, and giving the CSM a
short ranked list with reasons. In the demo, scores are made up to show the
experience; no real model runs behind it.

Two model words, in plain language:

- **Precision:** when we flag an account as risky, how often are we right?
  Low precision means false alarms and wasted CSM time.
- **Recall:** of all accounts that actually churn, how many did we flag in
  time? Low recall means we missed real risk.

These pull against each other. A tight threshold gives fewer false alarms but
misses accounts. A loose threshold catches more risk but creates noise. The
right balance depends on how much time CSMs have, which is why I would set the
threshold with them, not alone.

## Metrics (proposed)

North star: **actioned risk**. Finding risk is only half the job. The real
question is whether someone acted in time.

Baseline means where a team starts before this product. Targets are what I
would aim for in a hypothetical v1. None of these are measured results.

| Metric | Definition | Baseline framing | Proposed v1 target | How I would measure it |
|---|---|---|---|---|
| Actioned risk (north star) | Flagged at-risk accounts that got a save action before the renewal window ÷ all flagged at-risk accounts | No single list, so actions depend on manual checks | 70% or more | Insight status marked actioned in product, reviewed weekly |
| Insight action rate | Insights marked actioned ÷ insights generated | No insight feed today | 60% of high-priority insights actioned within 7 days | Product events on insight status |
| Time to insight | Time from signal crossing threshold to insight in feed | Manual report cycle, often weekly | Under 24 hours for high-confidence signals | Signal timestamp vs insight timestamp |
| Churn-risk precision | Flagged accounts that churned or downgraded ÷ all flagged accounts | No model flags today | Review every model version; no single fixed number without knowing CSM capacity | Model flags compared with renewal outcomes |
| Churn-risk recall | Churned accounts flagged in time ÷ all churned accounts | Risk often found at cancellation | Track with precision; improve without flooding CSMs | Renewal outcomes compared with earlier flags |
| Sentiment coverage | Active accounts with a current sentiment score ÷ active accounts | Survey data scattered | 90% or more, gaps shown clearly | Sentiment data freshness report |
| Weekly active accounts | Accounts with at least one weekly active user of this tool | Zero, product does not exist yet | Grow segment by segment after launch | Product usage by account |

Guardrails I would not trade away:

- Every insight must explain why it fired. No bare score.
- Alert volume is capped. A noisy feed gets ignored.
- Customer data stays inside that customer's boundary.

## Solution (proposed v1)

Three steps. Only the third step would be visible to users.

**1. Pull data together.** Sources: CRM, support tickets, billing, and product
usage, matched per account. I expect this to be the slow, unglamorous part,
because data quality differs per customer. If one signal is missing, the
product should say so, not show a false zero.

**2. Score each account.** A model would estimate churn risk, with sentiment
direction and expansion signals next to it. A health score would help a quick
scan: usage about 40%, sentiment 25%, ticket load 20%, payment behaviour 15%.
These are indicative weights I chose to make the score explainable, not a
tested formula.

Sentiment would be a −100 to +100 score from surveys and ticket tone. It is
not NPS. NPS asks one recommendation question; sentiment here would track how
account communication and survey responses are moving.

**3. Turn it into a to-do.** Each flag becomes an insight: what changed, why it
matters, a suggested next step, and an owner. The ranked list comes first;
charts are supporting detail. I put the ranked list first because a CSM's
Monday question is who to call first, not what the trend looks like.

Proposed v1 features: health scores, churn-risk flags with top reason,
insights feed, sentiment trend, segment and risk filters, search, and
onboarding help so users actually start using it. The demo shows the
dashboard part of this list.

## User stories

- As a CSM, I want a ranked list of at-risk accounts on Monday, so I plan my
  week around saves, not spreadsheets.
- As a CSM, I want every alert to explain itself, because I have to repeat the
  reason to the customer. "The model said so" is not enough.
- As a PM, I want sentiment and adoption by segment, so I can separate a real
  trend from one loud account.
- As a support lead, I want abnormal ticket load flagged per account, so we
  fix the cause.
- As an account owner, I want expansion signals with usage numbers, so my
  proposal is based on evidence.

## How I would test this before building

1. **Problem interviews:** talk to 5–8 CSMs about how they spot risk today.
   If my Monday-morning framing is wrong, I want to know before designing
   more.
2. **Data check:** confirm which signals exist and how clean they are in a
   real CRM, support and billing stack. A score built on missing data is
   worse than no score.
3. **Back-test:** run the proposed scoring logic on last quarter's data. Would
   it have flagged the accounts that churned, early enough to act? What would
   precision and recall have been?
4. **Demo walkthroughs:** put this demo in front of CSMs and watch whether
   the ranked list answers their first question or creates new ones.

## How I would roll it out, if the tests passed

- Start with one segment and a small group of CSMs, with weekly feedback on
  false alarms and missing signals.
- Add segments in batches only after precision and action rate look healthy.
- Train users on reading reasons, marking actions, and reporting wrong flags.
- Review actioned risk, precision, recall and sentiment coverage every month,
  and fix the biggest trust problem first, not the most requested chart.

## Acceptance criteria I would set for v1

- A CSM can see ranked at-risk accounts without opening another tool.
- Every high-priority insight shows reason, suggested next step and owner.
- Filters by segment and risk update KPIs, charts, insights and table
  together. (The demo already behaves this way.)
- Missing data shows as "—", never as zero.
- Sentiment score is labelled clearly and is not presented as NPS.
- Role-based access: users see only accounts they are allowed to see.
- No customer data is used to train models for another customer.

## What I would cut from v1, and why

Automated outreach to customers is the first thing I would cut. A wrong
automated email to an enterprise customer can damage trust more than a manual
save helps. Human stays in the loop; the product's job is to make the human
early and prepared.

Also out of my proposed v1: writing back into billing systems (high
integration cost, low user value), a custom model per customer (not enough
data to do it honestly), and a mobile app (portfolio reviews happen on
desktop).

One deliberate limitation: sentiment would probably arrive in a nightly batch
in v1, so it can lag about a day behind other signals. Moving surveys to
streaming is a v1.1 idea. The demo shows this gap honestly with "—" for two
accounts.

## Privacy and data rules I would design around

- Per-customer data isolation.
- No training on one customer's raw data to benefit another customer.
- Role-based access by account ownership.
- Missing signals shown as missing, not hidden.

I am not claiming any security certification. These are product rules, stated
so a real team could check them.

## Risks and open questions

**False positives can kill trust.** If CSMs get too many wrong alerts, they
stop reading. My mitigations: explanations on everything, alert caps,
priority levels, and reviewing precision and recall together.

**Data quality is uneven.** The messiest accounts may be the ones most likely
to churn. Ingestion would need health checks, and the screen must say when a
signal is missing.

**Insight fatigue.** If the feed creates work faster than CSMs can clear it,
good insights also get ignored. Ranking and caps matter as much as the model.

Open questions I do not have clean answers to: Which signal best predicts a
successful save, not only churn? Those are different questions. And how early
is too early to warn? Six months before renewal may be too early to act; six
weeks may be too late. My guess is the answer depends on contract size, but it
is a guess I would test.

---

*Palak Gupta, Associate Product Manager. Self-initiated case study, December
2026. The demo uses fictional sample data — no real customers, no real data.*
