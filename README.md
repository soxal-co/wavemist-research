# Wavemist research notes

[Wavemist](https://wavemist.io) is an AI intelligence platform for entertainment production. This repo is our **open research notebook**: the statistical and privacy problems we are working on, what we learn from the community, and what we change because of it. No product code lives here — problems, results, and discussion.

## The core problem

Most of the economy has no market-rate intelligence. Outside high-volume consumer markets, prices live in sparse, unstructured commercial documents, and no validated system turns them into statistically honest, privacy-preserving market analytics. Live-event production is an acute case: a regional market may generate only tens of comparable price observations per category.

Our open research question: **useful + private + honest market statistics in the n = 5–50 regime.** Classical differential privacy destroys utility at these sizes; naive aggregation risks re-identification; and estimates without calibrated uncertainty mislead the people who rely on them.

We are pursuing this under an NSF SBIR track, with scientific supervision from the differential-privacy community, targeting peer-reviewed publication. Prior art of the motion: [our discussion with the OpenDP maintainers](https://github.com/opendp/opendp/discussions/2762) — which led to a production hardening of our release governance the same day.

## How to participate

- **Work in live events?** (production, AV, venues, staging, power, labor) — we are running structured customer-discovery interviews through the NSF I-Corps program. 20–30 minutes, nothing sold, and we share what we learn back with participants. See the pinned discussion, or email allen@wavemist.io.
- **Work in privacy / statistics?** Critique our methods in Discussions. We ship fixes when you are right, and say so publicly.
- **Just curious?** Watch the repo. Findings post here as they firm up.

## Ground rules

We publish outcomes and open problems, not implementation internals. Aggregate statistics quoted here always respect the same disclosure floors our product enforces (no small-count releases, no contributor-identifying data, ever).
