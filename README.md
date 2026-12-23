# AI-Powered Customer Insights Platform

**A product case study by Palak Gupta, Associate Product Manager — December 2026**

Hi, I'm Palak Gupta. This is a self-initiated product case study I did in
December 2026 to practise product thinking on a real problem: enterprise teams
often notice a customer is leaving only when the cancellation email arrives,
even though the warning signs were there for weeks.

To be clear about what this is: it is a concept, a PRD and a working demo with
sample data. It is not a live product, it has no real users, and I am not
claiming any business results from it. What it shows is how I frame a problem,
define metrics, make scope trade-offs, design an interface and build a demo to
test my own thinking.

## Why I picked this problem

Churn signals usually sit in different tools — product usage in one place,
support tickets in another, billing somewhere else, sentiment in surveys nobody
reads weekly. The person who needs them, usually a customer success manager,
starts Monday asking "who do I call first, and what do I say?" and has to
stitch the answer together by hand.

I wanted to design the tool that answers that question: one dashboard that
brings the signals together, ranks the accounts that need attention, and
explains why each account was flagged.

## What I did

- Framed the problem and the target user, and wrote down what I was assuming
  (see [`PRD.md`](PRD.md)).
- Defined a north-star metric — **actioned risk**: of the accounts flagged at
  risk, how many got a save action in time — plus supporting metrics and
  guardrails. All numbers are proposed targets for a hypothetical v1, not
  results.
- Made scope trade-offs: what a v1 would include, what I would cut and why
  (the biggest cut: no automated outreach to customers).
- Designed the interface around one decision I can defend: the ranked to-do
  list comes first, charts second, because the user's Monday question is "who
  do I call first?", not "show me a chart".
- Built a working interactive demo ([`index.html`](index.html)) with sample
  data so the idea can be clicked through, not just read about.

## What "AI" means here

Predictive scoring, not generative AI. In a real version, a model would
estimate each account's churn probability from behaviour signals: usage drop,
ticket load, payment behaviour, and whether the main user still logs in.
Simple rules would then rank the insights and limit how many alerts go out.
Every insight must explain why it fired, because a score nobody can explain is
a score nobody trusts. The demo uses made-up scores to show the experience; no
real model is running behind it.

## Try the demo

Open [`index.html`](index.html) in any browser. No build step, no server, no
dependencies. It also works as-is on GitHub Pages (Settings → Pages → deploy
from `main`).

What is in it:

- 12 sample accounts and 28 sample insights. All names start with "Demo" and
  all numbers are invented for the demo.
- A ranked insights list. Each insight says why it fired and suggests a next
  step.
- Account health scores, churn-risk flags and sentiment, with segment and risk
  filters plus search. The filters work; numbers, charts and table all update
  together.
- Health score combines usage (about 40%), sentiment (25%), ticket load (20%)
  and payment behaviour (15%). These are indicative weights I chose to make
  the score explainable, not a tested formula.
- Sentiment is a −100 to +100 score from surveys and ticket tone. It is not
  NPS.
- A sentiment trend chart and a churn-risk breakdown, drawn with inline SVG.
- Two accounts with missing sentiment, shown as "—". That is deliberate: in a
  real product, survey data often arrives in batches, so gaps are normal and
  the screen should show them honestly instead of showing zero.

## What I learned

- The hardest part of this product is not the score, it is trust. If the feed
  cries wolf, people stop reading it, so alert limits and explanations matter
  as much as model quality.
- Precision and recall pull in opposite directions, and the right balance
  depends on how much time the user has to chase false alarms. There is no
  single correct threshold.
- Writing acceptance criteria before designing screens forced me to decide
  what "working" means, which made the design choices easier to defend.

## What I would do next, with real users and data

- Talk to 5–8 customer success managers about how they spot risk today, and
  test whether my problem framing matches their Monday morning.
- Check which signals are actually available and clean in a real CRM, support
  and billing stack before promising any score.
- Test the ranked list against last quarter's real churn: would it have
  flagged those accounts in time? That is the first honest test of the idea.
- Only then discuss building a v1, starting with one segment and a small group
  of users, measuring actioned risk from week one.

## Tech notes

One self-contained HTML file, plain CSS and JavaScript. No frameworks, no
CDNs. It works offline by double-clicking it, so the demo does not break
because some library changed.

## Find me

[LinkedIn](https://www.linkedin.com/in/palak-gupta-a3ba1a383/) ·
[GitHub](https://github.com/palak-gupta-pm)
